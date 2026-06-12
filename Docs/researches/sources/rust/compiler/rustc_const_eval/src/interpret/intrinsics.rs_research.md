# Research: sources/rust/compiler/rustc_const_eval/src/interpret/intrinsics.rs

## Purpose

This file implements non-SIMD intrinsics and intrinsic-like operations that the interpreter evaluates directly instead of entering MIR. The handled operations are shared by CTFE and Miri-style machines and include type reflection, layout queries, arithmetic intrinsics, pointer/memory primitives, floating-point helpers, vtable queries, C variadic operations, and non-diverging MIR intrinsics.

## Important APIs/data structures

- `InterpCx::eval_intrinsic` dispatches by intrinsic symbol and returns whether the intrinsic was fully emulated.
- `alloc_type_name`, `write_type_id`, and `read_type_id` implement type-name and `TypeId` support using global allocations and pointer provenance metadata.
- `MinMax`, `MulAddType`, and `VarArgCompatible` encode floating-point min/max semantics, fused versus relaxed multiply-add, and C vararg compatibility results.
- `eval_nondiverging_intrinsic` handles MIR-level `Assume` and `CopyNonOverlapping`.
- Numeric helpers include `numeric_intrinsic`, `exact_div`, `saturating_arith`, and `float_to_int_checked`.
- Memory helpers include `copy_intrinsic`, `write_bytes_intrinsic`, `compare_bytes_intrinsic`, `raw_eq_intrinsic`, `typed_swap_nonoverlapping_intrinsic`, and `ptr_offset_inbounds`.
- Floating-point helpers include unary abs, min/max, copysign, rounding, and multiply-add implementations over f16/f32/f64/f128.
- Vararg helpers include `validate_c_variadic_argument`, `validate_c_variadic_compatible_ty`, and `va_list_key_field`.

## Control flow

`eval_intrinsic` first forwards any `simd_*` symbol to `eval_simd_intrinsic`. Otherwise it matches the symbol and evaluates the operation by reading `OpTy` arguments, consulting layouts or type arguments, writing into `dest`, and finally calling `return_to_block(ret)`. Unsupported intrinsics return `false` without advancing control flow so the caller can try another handling path.

Reflection intrinsics build or inspect global metadata: `type_name` creates a deduplicated byte allocation, `type_id` writes hash bytes decorated with type-id provenance, and `type_id_eq` reads and compares that provenance. Layout intrinsics use `layout_of`, `size_and_align_of_val`, or vtable metadata. Arithmetic intrinsics delegate to existing interpreter unary/binary operations where possible, adding UB checks for exact division, nonzero count-leading/trailing-zero variants, saturating behavior, and pointer-offset invariants. Memory intrinsics compute target-size byte counts, align pointers, and use interpreter memory copy/write/read operations. C varargs deallocate and recreate va-list keys as arguments are consumed, validating type and value compatibility before copying.

## Dependencies

- Symbol dispatch uses `rustc_span::sym` and MIR intrinsic types.
- Type/layout support comes from `TyCtxt`, `TyAndLayout`, rustc ABI data layout, and target integer/float types.
- `rustc_apfloat` provides IEEE float implementations and rounding/status flags.
- Interpreter memory, pointer, scalar, projection, provenance, and UB helpers provide the execution substrate.
- Machine hooks influence NaN generation, float nondeterminism, min/max equal-zero handling, and fused multiply-add policy.
- The local `simd` submodule handles SIMD-specific symbols.

## Integration points

- Function-call execution calls into machine intrinsic hooks and then this shared evaluator for common intrinsic behavior.
- `discriminant.rs` integrates through the `discriminant_value` intrinsic.
- `eval_context.rs` provides caller-location, dynamic size/alignment, control-flow return, and NaN adjustment services used here.
- Memory and pointer modules provide dereference, alignment, allocation access, byte copying, and va-list storage primitives.
- SIMD code reuses helpers from this file, including `numeric_intrinsic`, `saturating_arith`, floating min/max, multiply-add, and float-to-int checking.

## Risks

- Pointer intrinsics are UB-sensitive: `ptr_offset_from` must prove both pointers are compatible and the intervening range is in-bounds before dividing by pointee size.
- Raw byte operations intentionally strip provenance for comparison/equality, which must match intrinsic semantics without accidentally validating typed values.
- `TypeId` relies on every pointer-sized chunk carrying consistent provenance and hash fragments; partial corruption must be reported as UB.
- Floating-point behavior is machine-parameterized for NaNs, relaxed nondeterminism, signed zero min/max, and multiply-add fusion.
- C variadic compatibility approximates C rules and must account for same-size signed/unsigned values and recursive pointer target compatibility.
- Intrinsic dispatch must advance control flow only when fully handled; returning the wrong boolean would skip or duplicate execution.

## Test/build signals

- Tests should cover `type_name`, `TypeId` construction/comparison corruption, `needs_drop`, `size_of`, `align_of`, `offset_of`, `variant_count`, caller location, `size_of_val`, discriminants, exact division UB, saturating arithmetic, byte copies, raw equality, vtable size/alignment, float rounding/min/max/fma, pointer offsets, and C varargs.
- Miri tests are important for provenance, pointer, va-list, and machine-specific float behavior; CTFE tests cover compile-time intrinsic availability.
- Non-diverging MIR intrinsic tests should exercise false `assume` and overlapping/non-overlapping copy behavior.
- Build sensitivity is concentrated in rustc symbol names, MIR intrinsic enums, `TyKind` variants, and interpreter memory/provenance APIs.
