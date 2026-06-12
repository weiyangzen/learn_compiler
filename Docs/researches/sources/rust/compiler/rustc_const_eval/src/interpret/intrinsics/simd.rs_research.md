# Research: sources/rust/compiler/rustc_const_eval/src/interpret/intrinsics/simd.rs

## Purpose

This file implements SIMD intrinsics for the interpreter. It evaluates lane-wise vector operations, reductions, masks and bitmasks, casts, shuffles, gathers/scatters, masked loads/stores, fused multiply-add, and funnel shifts without entering MIR. It is the SIMD-specific dispatch target for `intrinsics.rs`.

## Important APIs/data structures

- `InterpCx::eval_simd_intrinsic` is the central dispatcher and returns whether the SIMD intrinsic was emulated.
- `fminmax_op` adapts scalar float min/max helpers to SIMD lanes.
- `check_simd_ptr_alignment` enforces alignment policy for masked load/store using `SimdAlign::{Unaligned,Element,Vector}`.
- `simd_bitmask_index` maps lane indexes to bit positions with endian awareness.
- `bool_to_simd_element` converts boolean comparison results to SIMD mask elements using all-zero/all-one bit patterns.
- `simd_element_to_bool` validates mask lanes and rejects values other than all-zero or all-one.
- The module reuses scalar interpreter APIs such as `project_to_simd`, `project_index`, `read_immediate`, `write_immediate`, `binary_op`, `unary_op`, pointer casts, float conversion, and memory reads/writes.

## Control flow

`eval_simd_intrinsic` forces the destination to an addressable memory place, then dispatches by symbol. Insert, extract, and splat copy lanes between projected vector elements with explicit bounds checks where type checking does not cover runtime indexes. Unary and binary groups select an internal operation enum, iterate over lanes, read operands, evaluate scalar operations, and write lane results. Comparisons convert `bool` results into all-bits mask elements.

Reductions initialize from the first lane or an explicit accumulator and fold the remaining lanes. Selection intrinsics choose lane values based on vector masks or compact bitmasks; bitmask conversions are capped at 64 lanes rounded to bytes and respect target endianness. Cast intrinsics distinguish safe numeric casts, unchecked float-to-int casts with representability checks, pointer-to-pointer casts, and exposed-provenance pointer reconstruction. Shuffle intrinsics route each result lane to either left or right input vectors and reject out-of-range indexes. Gather/scatter and masked load/store conditionally dereference pointer lanes or contiguous pointer offsets, applying requested alignment checks. FMA and funnel-shift intrinsics perform specialized per-lane arithmetic and reject overflowing shifts.

## Dependencies

- `intrinsics.rs` exposes `MinMax`, `MulAddType`, and scalar helpers used by this module.
- `rustc_apfloat` supplies float types and rounding modes.
- rustc type/layout APIs provide `TyKind`, SIMD size/type extraction, scalar integer truncation, backend representation, and endian data layout.
- Interpreter projection, scalar, pointer, memory, and arithmetic helpers provide lane-level execution.
- Machine hooks influence float NaN, min/max, and relaxed fused-multiply-add behavior through reused scalar helpers.

## Integration points

- `intrinsics.rs::eval_intrinsic` forwards every symbol whose name starts with `simd_` to this dispatcher.
- Scalar arithmetic and float helper methods in `intrinsics.rs` are reused for lane operations, keeping scalar and SIMD semantics aligned.
- Memory modules are used by gather/scatter and masked load/store through pointer dereference, unaligned mplaces, and byte writes.
- Target layout information from `InterpCx` controls bitmask endian mapping and alignment checks.

## Risks

- SIMD masks are not Rust `bool`; they must be exactly all-zero or all-one integer lane values, and invalid masks are UB.
- Bitmask intrinsics currently reject vectors needing more than 64 bits, so tests and callers must handle the unsupported path.
- Masked load/store pointer alignment depends on a const generic alignment mode and vector backend representation; incorrect layout assumptions would misclassify UB.
- Shift and funnel-shift operations must include lane-specific UB messages for overflowing shifts.
- Float-to-int unchecked SIMD casts must reject NaN and out-of-range inputs, while safe casts use normal conversion behavior.
- Destination forcing and lane projection mean all vector shape assertions depend on earlier type checking; where type checking is insufficient, this file adds explicit runtime checks.

## Test/build signals

- Tests should cover insert/extract bounds, splat, unary numeric and float ops, binary arithmetic/comparisons, saturating ops, reductions, `simd_select`, bitmask endian behavior, casts, shuffles, gather/scatter, masked load/store alignments, fma variants, and funnel shifts.
- UB tests should include invalid masks, out-of-range shuffle indexes, oversized bitmasks, bad float-to-int casts, and overflowing shifts with lane reporting.
- Cross-target testing is useful because endian and SIMD alignment behavior affect observable results.
- Build sensitivity is high around rustc SIMD symbol names, `SimdAlign`, backend representation variants, and helper signatures shared with `intrinsics.rs`.
