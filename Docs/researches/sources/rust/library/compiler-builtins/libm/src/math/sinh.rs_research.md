# Research: sources/rust/library/compiler-builtins/libm/src/math/sinh.rs

## Purpose
Implements f64 hyperbolic sine.

## Important APIs/Data Structures
Public API is `sinh(x: f64) -> f64`.

## Control Flow
The function extracts sign and absolute value. For `|x| < log(DBL_MAX)`, it uses `expm1(absx)` and separate formulas for `|x| < 1` and larger finite inputs. Tiny inputs return `x`. For overflow-range or NaN inputs, it returns `2*h*expo2(absx)`.

## Dependencies
Uses `expm1` and `expo2`.

## Integration Points
Exported by `mod.rs`.

## Risks
Boundary constants around `log(DBL_MAX)` and tiny thresholds control overflow and spurious-underflow behavior. Sign is applied through `h`.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` is present.
