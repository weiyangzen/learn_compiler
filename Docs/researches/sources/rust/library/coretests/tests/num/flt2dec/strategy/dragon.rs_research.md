# Research: sources/rust/library/coretests/tests/num/flt2dec/strategy/dragon.rs

## Purpose
This file tests the Dragon float-to-decimal strategy implementation directly. It validates Dragon's big-integer power-of-ten helper, shortest conversion, exact conversion, and integration with final string formatting helpers.

## Important APIs and Data Structures
The tests import `Big32x40` as `Big` for bignum comparisons and `core::num::imp::flt2dec::strategy::dragon::*` for `mul_pow10`, `format_shortest`, and `format_exact`. Shared assertions and fixture functions come from the parent `flt2dec` module.

## Control Flow
`test_mul_pow10` builds powers of ten incrementally and checks `mul_pow10` against repeated multiplication by 10 for exponents `1..340`. `shortest_sanity_test` runs shared shortest sanity suites for `f64`, `f32`, target-gated `f16`, and additional boundary cases. `exact_sanity_test` runs shared exact suites, skipping `f64` on MSVC because of a documented runtime `exp2` concern. The remaining tests route Dragon through shared shortest/exact fixed and exponential string-format harnesses.

## Dependencies
The file depends on Dragon internals from `core::num::imp::flt2dec::strategy::dragon`, the core bignum implementation, and the parent module's test helpers.

## Integration Points
Dragon is the fallback/reference strategy used by random equivalence tests and by optimized Grisu comparisons. This file ensures that reference path remains correct for deterministic fixtures before other tests rely on it.

## Risks
Because Dragon is used as the fallback oracle elsewhere, defects here can mask optimized-strategy defects. Some exact cases are platform-sensitive through `exp2`, and Miri skips the exact sanity test because it is slow.

## Test/Build Signals
Passing tests indicate Dragon's bignum scaling, shortest digit generation, exact digit generation, and string formatting integration satisfy the shared `flt2dec` expectations.
