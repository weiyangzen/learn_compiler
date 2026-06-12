# Research: sources/rust/library/compiler-builtins/libm/src/math/acosh.rs

## Purpose

Implements double-precision inverse hyperbolic cosine with formulas chosen for accuracy in different input ranges.

## Important APIs/Data Structures

The main API is `acosh(x: f64) -> f64`, with constant `LN2`. It imports `Float` for `SIGN_MASK` and uses `log`, `log1p`, and `sqrt` from sibling math modules.

## Control Flow

The function reads raw bits and branches by magnitude. For `|x| < 2`, including invalid `x < 1`, it computes `log1p((x-1) + sqrt((x-1)^2 + 2(x-1)))`, relying on called functions to produce domain errors for invalid inputs. For `2 <= x < 2^26`, it computes `log(2x - 1/(x + sqrt(x*x - 1)))`. For very large positive inputs, negative large inputs, or NaNs, it returns `log(x) + ln2`.

## Dependencies

Dependencies are sibling `log`, `log1p`, `sqrt`, and the float sign mask. The implementation is re-exported through the math module and crate root.

## Integration Points

Operation metadata exposes this as `acosh`; `precision.rs` assigns the `Acosh` tolerance and includes a Musl-specific override for negative-domain behavior. It is used by generic helper `Libm::<f64>::acosh`.

## Risks

The main risks are domain handling for `x < 1`, cancellation near `x = 1`, and overflow/precision behavior for large inputs. Because invalid domain behavior is delegated to inner operations, changes to `sqrt`, `log`, or `log1p` can alter `acosh` results.

## Test/Build Signals

Expected tolerance is four ULP for `Acosh`. Edge-case tests around `1`, `2`, large values, negative inputs, NaNs, and infinities are the most informative signals.
