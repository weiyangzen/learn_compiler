# Research: sources/rust/library/core/src/num/imp/flt2dec/estimator.rs

## Purpose

`estimator.rs` provides a fast decimal-exponent estimate for float-to-decimal conversion. It approximates `ceil(log10(mant * 2^exp))` closely enough that downstream Dragon logic only needs a small fixup.

## Important APIs and Data Structures

- `estimate_scaling_factor(mant: u64, exp: i16) -> i16` is the only function.
- The constant `1292913986` is `floor(2^32 * log10(2))`.

## Control Flow

The function computes the bit length of a positive mantissa, adds the binary exponent, multiplies by the fixed-point `log10(2)` approximation, shifts down by 32, and returns the underestimating decimal exponent candidate.

## Dependencies

The file is standalone and uses integer operations only. `strategy/dragon.rs` imports it for both shortest and exact formatting setup.

## Integration Points

Dragon uses the estimate to choose an initial decimal scale `k`, then corrects around that estimate while setting up big integers. This keeps exact formatting efficient without requiring floating-point math.

## Risks

The function assumes `mant > 0`; callers enforce finite nonzero decoded inputs. If the estimate stopped being a tight underestimate, Dragon's scale fixup assumptions could fail or require more expensive correction logic.

## Test and Build Signals

Signals include Dragon formatting tests over exponent extremes, values near powers of ten, and random decoded mantissa/exponent pairs. Debug or property tests can verify the documented `10^(k0-1) < value <= 10^(k0+1)` envelope.
