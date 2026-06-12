# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/mir/eval/shim/simd.rs

## Purpose

`simd.rs` implements the SIMD-specific subset of MIR interpreter intrinsic shims. It handles selected `simd_*` intrinsics after `shim.rs` strips the `simd_` prefix and delegates to `Evaluator::exec_simd_intrinsic`.

## Important APIs and Data Structures

- `Evaluator::detect_simd_ty` determines the vector lane count and lane type from an ADT SIMD type. It supports generic SIMD layouts with element and length parameters and a fallback for struct-like SIMD representations whose fields define lane count and type.
- `Evaluator::exec_simd_intrinsic` dispatches supported SIMD intrinsic names and writes raw result bytes to the destination interval.
- Supported operation groups are bitwise `and`, `or`, `xor`; comparisons `eq`, `ne`, `lt`, `le`, `gt`, `ge`; `bitmask`; and `shuffle`.
- The implementation uses core evaluator data structures imported via `super::*`, especially `IntervalAndTy`, `GenericArgs`, `Interval`, `Locals`, `MirSpan`, `Ty`, `TyKind`, `AdtId`, `MirEvalError`, `from_bytes!`, and `not_supported!`.

## Control Flow

`exec_simd_intrinsic` matches the stripped intrinsic name. Bitwise operations zip left and right operand bytes and apply the byte operator directly. Comparison operations detect the SIMD lane layout, split both operands into lane-sized chunks, compare bytes from high to low, adjust signed comparisons based on the lane type, and emit all-ones or all-zero byte masks per destination lane. `bitmask` scans each vector lane and sets a result bit when the lane is nonzero. `shuffle` reads array indices, chains left and right lane chunks into one virtual source vector, copies the selected lanes, and errors on out-of-bounds indices.

`detect_simd_ty` first expects `TyKind::Adt`. If the second generic argument is a constant length, it evaluates that length with `try_const_usize` and reads the first generic argument as the element type. If no length parameter is present and the ADT is a struct, it uses the number of fields as lane count and the first field's instantiated type as lane type.

## Dependencies

The file depends on `crate::consteval::try_const_usize` for evaluating lane counts and shuffle index lengths. It relies on `Evaluator` memory reads/writes, type inspection through next-solver `TyKind`, field metadata from the database, and `from_bytes!` for little-endian index decoding. It is tightly coupled to `shim.rs`, which calls it only for `simd_` intrinsics.

## Integration Points

`shim.rs::exec_intrinsic` is the only direct caller, after stripping the `simd_` prefix from intrinsic names. Results are written into the same destination intervals used by the general interpreter. Type detection depends on rust-analyzer's representation of SIMD ADTs and field type instantiation, so it integrates with the type database and const-eval length support.

## Risks

The SIMD implementation is narrow and byte-oriented. It supports only a small intrinsic subset and reports unknown names as `NotSupported`. Comparison semantics assume lane chunks can be ordered by byte comparison with a signed high-byte correction; this may not cover floating-point SIMD or all integer lane edge cases. `bitmask` uses a `u64`, so vectors wider than 64 lanes risk truncation or shifting issues. `shuffle` assumes both inputs have the same lane size derived from the left vector and reports out-of-bounds indices as internal errors. SIMD type detection can fail for ADTs without the expected generic shape or struct fields.

## Test and Build Signals

Build signals include successful compilation when SIMD ADT representation, field APIs, or intrinsic names change. Test signals should cover generic and struct-field SIMD type detection, bytewise bit operations, signed and unsigned comparisons, destination mask widths, bitmask generation for zero and nonzero lanes, shuffle across left and right vectors, unevaluatable lane lengths, no-field SIMD structs, out-of-bounds shuffle indices, and unknown intrinsic names.
