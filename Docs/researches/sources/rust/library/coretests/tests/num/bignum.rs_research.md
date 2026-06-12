# Research: sources/rust/library/coretests/tests/num/bignum.rs

## Purpose
`bignum.rs` validates the internal fixed-size big integer implementation used by numeric conversion code.

## Important APIs/Data Structures
- `core::num::imp::bignum::tests::Big8x3` is imported as `Big`.
- `core::num::imp::bignum::Big32x40` covers a larger production-like limb configuration.
- Tested methods include `from_small`, `from_u64`, `add`, `add_small`, `sub`, `mul_small`, `mul_pow2`, `mul_pow5`, `mul_digits`, `div_rem_small`, `is_zero`, `get_bit`, `bit_length`, `Ord`, and `Debug`.

## Control Flow
The tests build small and boundary values, perform arithmetic, and compare the mutated result by dereferencing returned mutable references. Dedicated `#[should_panic]` tests cover overflow, underflow, and out-of-range bit access. Bit-length tests iterate through every bit position for both `Big8x3` and `Big32x40`. Formatting tests verify underscore-separated hexadecimal debug output.

## Dependencies
- Depends on private `core::num::imp::bignum` internals and test-only aliases.
- Uses panics as the expected signal for checked fixed-capacity overflow/underflow.

## Integration Points
- Supports decimal-to-float and float formatting internals that require exact fixed-width big integer arithmetic.
- The small `Big8x3` type makes boundary behavior easy to test; `Big32x40` verifies the larger configuration used by real conversion paths.

## Risks
- These are internal APIs, so representation or panic behavior changes can require coordinated test updates.
- Arithmetic overflow is capacity-dependent; expected panic thresholds encode limb width and limb count.
- Debug formatting is tested exactly and can fail on purely presentational changes.

## Test/Build Signals
- Passing indicates bignum arithmetic, bit inspection, ordering, and formatting remain correct for both small and large limb configurations.
- Panic tests confirm overflow/underflow is detected rather than silently wrapping.
