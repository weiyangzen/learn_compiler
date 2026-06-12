# Research: sources/rust/src/tools/miri/src/intrinsics/simd.rs

## Purpose

`intrinsics/simd.rs` implements a small set of SIMD intrinsics that Miri handles itself: per-lane floating math (`fsqrt`, `fsin`, `fcos`, `fexp`, `fexp2`, `flog`, `flog2`, `flog10`) and per-lane pointer provenance exposure. It projects SIMD operands into lane places and applies scalar helpers to each lane.

## Important APIs/Data Structures

- `EvalContextExt::emulate_simd_intrinsic` is the dispatcher for names after `simd_` has been stripped.
- `project_to_simd` returns a lane-projectable place plus lane count for operands and destinations.
- `HostUnaryFloatOp` selects host-backed scalar float operations.
- Scalar math helpers from `math.rs` handle `sqrt_op` and host unary operations.

## Control Flow

For `fsqrt`, the dispatcher reads one SIMD operand, projects operand and destination, verifies matching lane counts, then loops over lanes. Each lane's element type selects the appropriate apfloat specialization, including f128 for square root.

For host-backed unary intrinsics, the dispatcher maps the name to a `HostUnaryFloatOp`, loops over lanes, checks each lane is a float, and calls the matching f16/f32/f64 helper. f128 is not implemented for these host-backed operations.

For `expose_provenance`, each lane is read as an immediate. Raw-pointer to integer lanes call `pointer_expose_provenance_cast`; other element conversions are rejected as unsupported. Unsupported SIMD intrinsic names return `NotSupported`.

## Dependencies

The file depends on rustc apfloat semantics, rustc type inspection, the shared `check_intrinsic_arg_count`, `math.rs` scalar helpers, and interpreter SIMD projection, lane projection, immediate reads, pointer casts, and writes.

## Integration Points

`intrinsics/mod.rs` routes `simd_*` names here. The per-lane math behavior is intentionally shared with scalar math intrinsics, so NaN adjustment, fixed-value handling, and float non-determinism stay consistent. Pointer provenance exposure integrates with Miri's pointer-int cast tracking and provenance model.

## Risks

The implementation covers only a subset of SIMD intrinsics. f128 is supported for `fsqrt` but explicitly unimplemented for host-backed unary operations. Lane count and layout invariants are asserted, relying on rustc's SIMD intrinsic type checking. Unsupported element conversions in `simd_expose_provenance` are user-facing unsupported errors.

## Test/Build Signals

Tests should cover vector lane counts, f16/f32/f64/f128 square roots, host-backed unary operations for supported widths, f128 unsupported behavior, pointer-to-int provenance exposure, and rejection of unsupported element type pairs. Build coverage depends on compiling SIMD intrinsic paths and apfloat specializations.
