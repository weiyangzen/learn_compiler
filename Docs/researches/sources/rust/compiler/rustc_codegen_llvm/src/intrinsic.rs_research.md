# Research: sources/rust/compiler/rustc_codegen_llvm/src/intrinsic.rs

## Purpose

This file implements LLVM-backed lowering for Rust compiler intrinsics and explicit LLVM intrinsic calls. It is the central bridge from `rustc_codegen_ssa::traits::IntrinsicCallBuilderMethods` to concrete LLVM IR builder calls, handling math intrinsics, pointer and memory intrinsics, volatile and varargs operations, panic-catching shims, SIMD intrinsics, autodiff/Enzyme entry points, GPU offload setup, and retagging hooks.

The file also validates intrinsic monomorphizations during codegen and emits compiler diagnostics when the instantiated type shape does not match the operation.

## Important APIs and Data Structures

- `call_simple_intrinsic` maps many scalar floating-point Rust intrinsics such as `sqrtf32`, `powf64`, `sinf32`, `roundf64`, and `copysignf32` directly to overloaded LLVM intrinsics with the correct type parameter.
- `impl IntrinsicCallBuilderMethods for Builder` provides the backend-facing API:
  - `codegen_intrinsic_call` handles named Rust intrinsics.
  - `codegen_llvm_intrinsic_call` handles `extern "rust-intrinsic"` style LLVM intrinsic declarations and manages ABI-to-LLVM autocasts.
  - `abort`, `assume`, `expect`, `type_checked_load`, `va_start`, `va_end`, `retag_reg`, and `retag_mem` expose common intrinsic helpers used elsewhere in codegen.
- `intrinsic_fn` declares, validates, or upgrades LLVM intrinsic declarations and rejects target-specific intrinsics used on the wrong architecture.
- `can_autocast` and `autocast` reconcile Rust-side representations with LLVM intrinsic signatures, including struct repacking, `bf16` as `u16`, `<N x i1>` masks as integers, and AMX vector/tile casts.
- `catch_unwind_intrinsic` dispatches to platform-specific `__rust_try` builders: `codegen_msvc_try`, `codegen_wasm_try`, `codegen_gnu_try`, and `codegen_emcc_try`.
- `generic_simd_intrinsic` implements the broad `simd_*` family, with helper macros for type requirements and error reporting.
- `codegen_autodiff` lowers the `autodiff` intrinsic into Enzyme-backed calls.
- `codegen_offload` lowers the `offload` intrinsic into GPU/device offload metadata and launch handling.
- `get_args_from_tuple` ABI-decomposes tuple-packed intrinsic arguments for autodiff and offload calls.

## Control Flow

`codegen_intrinsic_call` obtains the intrinsic name from the instance and first attempts the simple floating-point mapping. It then uses a large match over `rustc_span::sym` symbols. Fast direct cases emit one LLVM intrinsic or builder operation, while special cases perform validation or custom IR construction before storing into the result place.

Major branches include:

- Scalar math and bit operations: `ctlz`, `cttz`, `ctpop`, `bswap`, `bitreverse`, saturating arithmetic, funnel shifts, carryless multiply, `fabs`, and `carrying_mul_add`.
- Memory and pointer operations: volatile loads/stores, unaligned volatile access, prefetch, `ptr_mask`, `raw_eq`, `compare_bytes`, `black_box`, GPU workgroup memory, and AMDGPU dispatch pointer.
- Exception handling: `catch_unwind` builds or reuses a private `__rust_try` shim with different LLVM EH constructs for MSVC SEH, wasm EH, GNU landing pads, or Emscripten C++ exceptions.
- ABI-sensitive varargs: `va_arg` checks target support and rejects promoted or unsupported scalar types before delegating to `emit_va_arg`.
- SIMD: names beginning with `simd_` are normalized for packed vector ABI oddities, then delegated to `generic_simd_intrinsic`.
- Autodiff/offload: feature and LTO configuration are checked, then lowering is delegated to Enzyme/offload helpers.

`codegen_llvm_intrinsic_call` builds the expected Rust function type, caches or declares the LLVM function, expands operands into LLVM call arguments, autocasts each argument to the declared intrinsic type, emits `LLVMBuildCallWithOperandBundles`, and autocasts the return value back to the Rust immediate type.

`generic_simd_intrinsic` validates the input and return type families, then handles select, splat, comparisons, shuffle, insert/extract, bitmasks, floating-point vector intrinsics, gather/scatter, masked load/store, reductions, pointer provenance casts, numeric casts, arithmetic, integer bit operations, pointer arithmetic offsets, and saturating arithmetic.

## Dependencies

This file depends heavily on:

- `rustc_codegen_ssa` traits and common types for backend-independent codegen contracts, operand/place handling, predicates, and SIMD comparison support.
- `rustc_middle::ty`, layout APIs, `Instance`, `TypingEnv`, ABI and pass-mode data.
- `rustc_abi` for layout primitives, alignment, address spaces, SIMD scalable-vector counts, and varargs status.
- `rustc_target` for architecture and OS decisions.
- Local LLVM backend modules:
  - `crate::builder::Builder` for IR construction.
  - `crate::context::CodegenCx` for module/session/type context.
  - `crate::llvm` for raw LLVM FFI wrappers and intrinsic declarations.
  - `crate::abi`, `type_of`, `va_arg`, `asm`, `attributes`, `declare`, `errors`.
  - `crate::builder::autodiff` and `crate::builder::gpu_offload` for specialized unstable features.

## Integration Points

- The trait implementation is consumed by generic MIR/codegen paths in `rustc_codegen_ssa`; this file is the LLVM-specific implementation of that contract.
- `intrinsic_fn` integrates with LLVM's intrinsic table and with Rust diagnostics for deprecated or unknown LLVM intrinsic names.
- Panic-catching shims integrate with the target EH personality and downstream panic runtime conventions.
- SIMD lowering integrates Rust's higher-level SIMD intrinsic names with LLVM vector instructions and LLVM masked memory intrinsics, including LLVM-version-dependent call signatures around LLVM 22.
- Autodiff lowering integrates `#[rustc_autodiff]` metadata, type trees, Enzyme call generation, and Fat LTO/linker-plugin-LTO requirements.
- Offload lowering integrates compiler offload metadata with generated globals and call handling for target kernels.
- `replaced_intrinsics` in `lib.rs` must stay aligned with intrinsics here that should not use fallback bodies.

## Risks

- The large symbol match is sensitive to LLVM version changes. The file already contains version gates for `minimumnum`/`maximumnum`, `carryless_mul`, `returnaddress`, and masked memory intrinsic alignment conventions.
- ABI conversion in `codegen_llvm_intrinsic_call`, `can_autocast`, and `autocast` is risky because mismatches can produce invalid IR or miscompiled target intrinsics.
- SIMD validation must match type checking assumptions. If type checking permits a shape not covered here, codegen can emit late diagnostics or hit `span_bug!`.
- Panic-catching shims depend on platform-specific LLVM EH semantics and panic runtime object layouts, especially MSVC `rust_panic` type-info naming and Emscripten catch data layout.
- Varargs lowering is target-sensitive and intentionally rejects promoted or unsupported scalar cases.
- Autodiff and offload branches enforce feature/LTO requirements at codegen time; missing checks or inconsistent metadata can lead to late failures.
- The `black_box` implementation relies on inline assembly availability and conservative memory clobbers, which can affect optimization behavior.

## Test and Build Signals

- Build signals should include compiling `rustc_codegen_llvm` and running codegen tests that exercise scalar intrinsics, SIMD intrinsics, target-specific LLVM intrinsics, and panic strategy variants.
- LLVM-version-sensitive tests are important for LLVM 22 and LLVM 23 boundaries because call signatures and available intrinsics differ.
- SIMD tests should cover invalid monomorphizations as well as generated IR for select, shuffle, masked load/store, gather/scatter, reductions, casts, bitmasks, and scalable-vector-supported cases.
- EH tests should include GNU, MSVC, wasm EH, and Emscripten targets when those configurations are available.
- Autodiff tests require `-Zautodiff` and suitable Enzyme availability; offload tests require `-Zoffload` and Fat LTO.
- This research pass did not run a compiler build or test suite; it inspected only the listed source file.
