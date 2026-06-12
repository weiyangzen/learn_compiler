# Research: sources/rustc_codegen_gcc/src/intrinsic/mod.rs

## Purpose

This file is the main intrinsic lowering implementation for the GCC codegen backend. It implements Rust compiler intrinsic calls, raw LLVM intrinsic calls, ABI argument storage helpers, integer bit-manipulation helpers, saturating arithmetic, and the GNU-style `catch_unwind` shim used for the Rust `try` intrinsic when unwinding is enabled.

It also declares the intrinsic submodules with `pub mod llvm;` and `mod simd;`, routing generic SIMD intrinsics to `simd::generic_simd_intrinsic` and raw LLVM intrinsic names to `llvm::intrinsic`.

## Important APIs and Data Structures

The central implementation is `impl IntrinsicCallBuilderMethods for Builder`, especially:

- `codegen_intrinsic_call`: lowers Rust-level intrinsics named by `rustc_span::sym`.
- `codegen_llvm_intrinsic_call`: resolves and emits calls to LLVM intrinsics through the GCC backend.
- `abort`, `assume`, `expect`, `type_checked_load`, `va_start`, and `va_end`: trait methods for miscellaneous intrinsic-like backend operations.

Floating-point helper APIs include:

- `float_intrinsic`: declares external compiler-builtins-style binary float functions.
- `get_simple_intrinsic`: maps common f32/f64 math intrinsics and `abort` to libc/GCC builtins.
- `get_simple_function_f128`: declares unary f128 functions such as `ceilf128`, `sqrtf128`, and `fabsf128`.
- `generic_f16_builtin` and `f16_builtin`: implement f16 math by casting arguments to f32, calling f32 builtins/libm functions, and casting the result back to f16.

ABI support is split across `ArgAbiBuilderMethods` and the local `ArgAbiExt` trait. `ArgAbiExt::store` handles direct, indirect, and cast ABI pass modes; `store_fn_arg` reads GCC function parameters according to `ArgAbi` and stores them into Rust places.

Integer helper methods on `Builder` implement `bit_reverse`, count-leading/trailing-zeroes, population count, rotates, and saturating add/sub. They use `RValue`, `Type`, builder locals, explicit GCC blocks, libgccjit builtins such as `__builtin_clz`, `__builtin_ctz`, overflow builtins, and Rust helper overflow functions for non-native 128-bit cases.

Exception support is implemented through `try_intrinsic`, `codegen_gnu_try`, `get_rust_try_fn`, and `gen_fn`.

## Control Flow

`codegen_intrinsic_call` starts by identifying the intrinsic symbol from the `Instance`. It first tries `get_simple_intrinsic`, then falls through a large match over Rust intrinsic symbols.

The direct Rust intrinsic paths include:

- common f32/f64 math through GCC/libc builtins;
- f16 math by widening to f32 and narrowing back;
- f128 unary/binary calls when `cx.supports_f128_type` is true;
- `powif16` and `powif128`;
- `is_val_statically_known` via `__builtin_constant_p`;
- `catch_unwind` through `try_intrinsic`;
- volatile loads and stores;
- integer intrinsics including `ctlz`, `cttz`, `ctpop`, `bswap`, `bitreverse`, rotates, and saturating arithmetic;
- `fabs` with type-based dispatch;
- `raw_eq` and `compare_bytes` through `memcmp`;
- `black_box` by storing the value and emitting volatile empty extended asm with a memory clobber;
- `ptr_mask` by integer-masking a pointer address;
- `simd_*` names through `generic_simd_intrinsic`.

If no branch handles the intrinsic, it returns `Err(Instance::new_raw(...))`, allowing the default intrinsic body path to take over.

At the end of successful lowering, non-unit results are stored into the destination place. Bool results are converted from immediate representation before storing.

`codegen_llvm_intrinsic_call` has a separate path. It caches functions per `Instance` and intrinsic name, resolves `llvm.fma.f16` specially to the non-target `fma` builtin, otherwise calls `llvm::intrinsic`, applies function attributes, flattens operand values into call arguments, emits the call, and applies cleanup callsite attributes when requested.

The integer helper control flow is explicit libgccjit IR construction. Zero-counting intrinsics build conditional blocks to avoid calling `clz`/`ctz` builtins with zero unless the intrinsic variant promises nonzero input. Popcount emits a loop using `value &= value - 1`. Signed saturating arithmetic uses overflow detection and conditional blocks; unsigned saturating arithmetic is branchless.

For `catch_unwind`, `try_intrinsic` calls the function directly and stores zero when the panic strategy cannot unwind. With unwinding and `feature = "master"`, it generates or reuses an internal `__rust_try` shim that invokes the try function, catches exceptions with `__builtin_eh_pointer`, calls the catch function, and returns `0` or `1`.

## Dependencies

This file depends heavily on rustc codegen traits and layout data: `IntrinsicCallBuilderMethods`, `ArgAbiBuilderMethods`, `BuilderMethods`, `ConstCodegenMethods`, `LayoutTypeCodegenMethods`, `OperandRef`, `OperandValue`, `PlaceRef`, `PlaceValue`, `BackendRepr`, `WrappingRange`, `ArgAbi`, and `PassMode`.

Local dependencies include `crate::builder::Builder`, `crate::context::CodegenCx`, `crate::abi::GccType`, `crate::common::{SignType, TypeReflection}`, `crate::type_of::LayoutGccExt`, and `crate::intrinsic::simd::generic_simd_intrinsic`. Under `feature = "master"`, it also uses `FnAbiOf`, `FnAbiGccExt`, `MiscCodegenMethods`, and `std::iter`.

External runtime and compiler dependencies include libgccjit, GCC builtins, libc/libm functions such as `sin`, `sqrt`, `memcmp`, and compiler-builtins-style f128 helpers such as `__powitf2`.

## Integration Points

This file is a backend trait implementation, so it is called by rustc's SSA/MIR codegen infrastructure whenever Rust intrinsics or LLVM intrinsics need to be emitted for this backend.

`llvm.rs` is integrated through `codegen_llvm_intrinsic_call`, which delegates target intrinsic name resolution to `llvm::intrinsic`. `simd.rs` is integrated through the `simd_` name branch and supplies generic SIMD lowering.

ABI integration happens through `ArgAbiBuilderMethods`: function arguments and call returns use the same storage logic as regular Rust ABI handling. The helper comments describe why cast pass modes sometimes require scratch stack storage plus `memcpy` instead of aliasing through a cast pointer.

Exception integration depends on the backend's invoke/personality support. The generated `__rust_try` shim uses backend functions for block creation, invoke emission, personality setup, target builtins, and function declaration.

## Risks

Several intrinsic branches are intentionally incomplete: `breakpoint`, `va_arg`, prefetch intrinsics, `va_start`, MSVC SEH `catch_unwind`, and non-master GNU try support are `unimplemented!` or stubbed. `type_checked_load` always returns zero and is marked unsupported. `expect` currently returns the condition unchanged, and `assume` is reduced to `expect`.

Floating-point lowering can differ from exact LLVM semantics. f16 math widens to f32 and narrows back. Some f128 helpers are declared by name and depend on target/runtime availability. Comments note that `fma`/`fmuladd` through libc can use expensive software emulation when target FMA is unavailable.

`is_val_statically_known` appears to compare `__builtin_constant_p` against zero, which yields a true result when GCC says the value is not constant. That branch should be checked against the intended Rust intrinsic semantics before relying on it.

`raw_eq` uses `memcmp` for most layouts and assumes zero-size memcmp is harmless. The integer-compare optimization is commented out because of unsupported/awkward integer widths in GCC. Padding bytes or ABI representation details can matter for raw equality behavior.

The hand-written integer helpers manipulate basic blocks directly and repeatedly switch the builder's current block. Incorrect block updates would corrupt subsequent IR. The 128-bit paths also depend on whether libgccjit supports native 128-bit integers.

Saturating signed arithmetic relies on GCC overflow builtins for native types and Rust helper overflow functions for 128-bit types. Incorrect signedness or width detection in `int_type_width_signed` would produce bad bounds or overflow decisions.

## Test and Build Signals

Important compile signals include successful builds with and without `feature = "master"`, and with targets that do and do not support f128 and native 128-bit integers. Missing builtin names, unsupported libgccjit casts, invalid block structure, and unresolved f128 helper symbols are likely failure modes.

High-value intrinsic tests include f16/f128 math, volatile loads/stores, `raw_eq`, `compare_bytes`, `black_box`, `ptr_mask`, all integer bit operations across 8/16/32/64/128-bit signed and unsigned types, saturating arithmetic at min/max boundaries, and `simd_*` fallback behavior.

Exception tests should cover `catch_unwind` with panic strategy abort and unwind. The GNU unwind path should verify both normal return and caught exception return values. Unsupported paths should either remain unreachable in target configurations or produce expected implementation failures.
