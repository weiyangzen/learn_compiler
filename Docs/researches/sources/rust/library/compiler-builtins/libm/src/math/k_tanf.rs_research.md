# Research: sources/rust/library/compiler-builtins/libm/src/math/k_tanf.rs

## Purpose
Private f32 tangent kernel for reduced f64 input, returning tangent or reciprocal tangent form.

## Important APIs/Data Structures
The API is `k_tanf(x: f64, odd: bool) -> f32`. Coefficient array `T` stores the single-precision tangent polynomial.

## Control Flow
The function evaluates independent polynomial groups in `z=x*x`, combines them into `r`, then returns `r` or `-1/r` depending on `odd`.

## Dependencies
No imports.

## Integration Points
Private import from `mod.rs`; used by f32 tangent code outside this listed subset.

## Risks
The polynomial is only valid for reduced inputs. The reciprocal branch can magnify errors near zero, so callers must route quadrants correctly.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` is present.
