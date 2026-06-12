# Research: sources/rust/library/alloctests/tests/sort/patterns.rs

## Purpose
Generates reusable integer input patterns for sort tests and benchmarks, including random, uniform, Zipf-distributed, partially sorted, equal, ascending, descending, sawtooth, and pipe-organ shapes.

## Important APIs/Data Structures
Public functions include `random`, `random_uniform`, `random_zipf`, `random_sorted`, `all_equal`, `ascending`, `descending`, `saw_mixed`, `saw_mixed_range`, `pipe_organ`, and `get_or_init_rand_seed`. It uses static `SEED_VALUE: OnceLock<u64>` and private seed helpers.

## Control Flow
Pattern functions create a base vector, optionally sort chunks or halves, and return `Vec<i32>`. Random functions seed `XorShiftRng` from `OVERRIDE_SEED` if present, otherwise from time on normal runs or a call-site hash under Miri.

## Dependencies
Imports `std::env`, `std::str::FromStr`, `std::sync::OnceLock`, `rand` distributions/prelude, `rand_xorshift::XorShiftRng`, and `crate::sort::zipf::ZipfDistribution`.

## Integration Points
Used by sort tests such as `partial.rs` and the broader sort suite to exercise algorithms against shapes known to expose best, worst, and adaptive cases.

## Risks
Time-based seeds improve coverage but can make failures hard to reproduce unless `OVERRIDE_SEED` is recorded. `saw_mixed` uses chunk sizing derived from inputs and must avoid zero-size chunks. Zipf generation depends on the sibling distribution module.

## Test/Build Signals
There are no direct tests in this file; downstream sort tests provide the signal. The seed override is the main debugging/build reproducibility hook.
