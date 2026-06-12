# Research: sources/rust/library/coretests/tests/num/flt2dec/strategy/grisu.rs

## Purpose
This file tests the Grisu float-to-decimal strategy implementation. It validates cached power selection, small power-of-ten lookup behavior, optimized shortest/exact generation, and formatted string integration.

## Important APIs and Data Structures
The tests import `core::num::imp::flt2dec::strategy::grisu::*`, including `CACHED_POW10`, `CACHED_POW10_FIRST_E`, `CACHED_POW10_LAST_E`, `ALPHA`, `GAMMA`, `cached_power`, `max_pow10_no_more_than`, `format_shortest`, and `format_exact`. Shared test fixtures come from the parent `flt2dec` module.

## Control Flow
`test_cached_power` verifies the cached table endpoints and then checks every exponent in the full `f64` range maps to a cached power inside the requested interval. `test_max_pow10_no_more_than` checks exact and one-less-than-exact thresholds for powers up to `10^9`. The remaining tests run shared shortest and exact sanity suites plus shortest/exact string-format suites using Grisu formatters.

## Dependencies
The file depends on Grisu internals from `core::num::imp::flt2dec::strategy::grisu` and on parent-module helpers for deterministic fixtures. Miri ignores the cached-power and exact-sanity tests because of runtime cost.

## Integration Points
Grisu is the optimized strategy compared against Dragon in `random.rs`. This file validates its internal lookup tables and direct formatting behavior before broader randomized equivalence checks run.

## Risks
Cached power range mistakes can cause rare formatting failures across extreme exponents. Exact `f64` sanity is skipped on MSVC in line with the Dragon strategy's platform note, so platform runtime differences can reduce coverage.

## Test/Build Signals
Passing tests indicate Grisu's cached scaling choices and digit generation meet the shared `flt2dec` deterministic expectations for enabled targets.
