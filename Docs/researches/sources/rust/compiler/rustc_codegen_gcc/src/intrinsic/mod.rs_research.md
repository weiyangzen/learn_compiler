# Research: sources/rust/compiler/rustc_codegen_gcc/src/intrinsic/mod.rs

## Purpose
`mod.rs` is the main intrinsic lowering module for `rustc_codegen_gcc`. It exports the LLVM intrinsic bridge, wires generic SIMD lowering, implements `IntrinsicCallBuilderMethods` for GCC codegen, handles Rust compiler intrinsics that can be lowered directly, and provides ABI argument storage helpers used by function-call codegen.

## Important APIs/Data Structures
- `pub mod llvm` exposes LLVM-name builtin mapping and adjustment helpers; `mod simd` supplies `generic_simd_intrinsic`.
- `get_simple_intrinsic()` maps common scalar math and abort intrinsics to libc or GCC builtins.
- `get_simple_function_f128()`, `f16_builtin()`, and `generic_f16_builtin()` lower f128/f16 math through external f128 functions or f32 builtins with casts.
- `impl IntrinsicCallBuilderMethods for Builder` defines `codegen_intrinsic_call()`, `codegen_llvm_intrinsic_call()`, `abort()`, `assume()`, `expect()`, type-checked load, varargs stubs, and retag stubs.
- `impl ArgAbiBuilderMethods for Builder` and `ArgAbiExt` store direct, pair, indirect, and cast ABI arguments into Rust places.
- Integer helpers on `Builder` implement `bit_reverse`, leading/trailing zero counts, `pop_count`, rotates, and signed/unsigned saturating add/sub.
- `try_intrinsic()`, `codegen_gnu_try()`, `get_rust_try_fn()`, and `gen_fn()` implement panic-catching support when unwinding and `feature = "master"` are available.

## Control Flow
For Rust intrinsics, `codegen_intrinsic_call()` reads the instance item name and dispatches through a large `match`. Simple scalar math calls go straight to a builtin or external function. f16 operations cast operands to f32, call f32 builtins, then cast back. f128 operations call named f128 helper functions when supported. Volatile loads/stores use the operand/place APIs, `raw_eq` and `compare_bytes` use `memcmp`, `black_box` stores the value then emits empty volatile extended asm, and `ptr_mask` masks the integer address form of a pointer.

Integer intrinsics first validate that the operand type is a basic integer through `int_type_width_signed()`. They then lower count-zeroes, popcount, byteswap, bitreverse, rotates, and saturating arithmetic using GCC operations, builtins, helper runtime calls for non-native 128-bit overflow, or explicit control-flow blocks. SIMD intrinsics are delegated to `generic_simd_intrinsic()`. Unknown intrinsics return `Err(Instance::new_raw(...))`, allowing rustc's fallback intrinsic body path to handle them.

For LLVM intrinsics, `codegen_llvm_intrinsic_call()` caches a resolved function per instance and per symbol. Most symbols are resolved through `llvm::intrinsic()`, while `llvm.fma.f16` is special-cased to the normal `fma` builtin. The method flattens Rust operand representations into raw call operands: zero-sized values are skipped, pairs are split, references are loaded by backend type, and scalar bools are normalized to immediate form. It then emits the call and applies cleanup callsite attributes when requested.

ABI storage flow starts with `store_fn_arg()`, which consumes current-function parameters according to `ArgAbi` pass mode. Pair arguments store two values, indirect arguments become `OperandValue::Ref`, direct arguments store immediately, and cast mode uses scratch stack space plus `store_cast()` and `memcpy()` to safely transform ABI representation back to the Rust layout.

## Dependencies
- rustc SSA traits: intrinsic calls, ABI argument building, layout/type/codegen helpers, constants, and builder methods.
- rustc MIR operand/place representations: `OperandRef`, `OperandValue`, `PlaceRef`, and `PlaceValue`.
- rustc type/layout data: `Instance`, `Ty`, `LayoutOf`, `BackendRepr`, `WrappingRange`, `ArgAbi`, and `PassMode`.
- libgccjit: `Function`, `FunctionType`, `RValue`, `Type`, comparisons, unary ops, and builtin declarations.
- Local modules for ABI lowering, GCC type conversion, builder operations, context state, SIMD intrinsic lowering, and layout-to-GCC type conversion.
- Panic/unwind support through `wants_msvc_seh`, GCC exception builtins, personality functions, and generated `__rust_try` shim code under `feature = "master"`.

## Integration Points
- This file is the trait implementation rustc_codegen_ssa calls when MIR codegen encounters Rust or LLVM intrinsics.
- `llvm.rs` is used by `codegen_llvm_intrinsic_call()` for LLVM intrinsic symbol resolution.
- `simd::generic_simd_intrinsic()` handles names beginning with `simd_`, keeping generic vector behavior separate from scalar and target-specific cases.
- The ABI helpers are called by broader function call/prologue codegen to place incoming arguments and returned call values into Rust locals.
- The try intrinsic integrates with panic strategy and exception personality handling, generating or caching an internal `__rust_try` function.

## Risks
- Several intrinsics are still `unimplemented!()` or unsupported, including `breakpoint`, `va_arg`, prefetch Rust intrinsics, `va_start`, and retag operations.
- `assume()` and `expect()` are placeholders; `assume()` currently routes through `expect()`, and `expect()` returns the condition unchanged.
- f16 lowering through f32 builtins can differ from true f16 operations in precision, rounding, and exception behavior.
- `raw_eq` currently uses `memcmp` for non-zero-sized values after an integer-compare path was commented out; padding bytes and ABI layout assumptions are relevant.
- Integer helper code manually builds control flow and must keep the builder's current block state synchronized after conditional branches.
- 128-bit handling depends on whether libgccjit supports native 128-bit integers; fallback helper calls and manual splitting need target coverage.
- GNU try support only exists under `feature = "master"` and non-MSVC SEH; other unwinding configurations can hit unimplemented paths.

## Test/Build Signals
- Intrinsic lowering tests should cover scalar math, f16/f128 math, volatile operations, raw equality, byte comparison, black box, pointer masking, integer bit operations, and saturating arithmetic.
- Type-error tests should verify `InvalidMonomorphization::BasicIntegerType` is emitted for integer intrinsics instantiated with non-integer types.
- SIMD tests should confirm `simd_` names delegate correctly and that errors do not attempt to store bogus results.
- ABI tests should include direct, pair, indirect, ignored, and cast argument modes, especially small aggregate casts through scratch memory.
- Panic/unwind tests need both abort and unwind panic strategies; GNU try behavior requires `feature = "master"`, while non-master unwind paths should be expected to fail until implemented.
- Build warnings around unused imports or cfg-gated code are meaningful because many paths are conditionally compiled on `feature = "master"`.
