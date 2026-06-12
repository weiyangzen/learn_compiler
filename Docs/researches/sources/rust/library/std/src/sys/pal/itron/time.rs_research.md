# Research: sources/rust/library/std/src/sys/pal/itron/time.rs

## Purpose
Provides ITRON time helpers for reading system time and converting Rust `Duration` values into μITRON timeout units.

## Important APIs/Data Structures
Public APIs are `get_tim`, `dur2reltims`, `with_tmos`, and `with_tmos_strong`. Private `dur2tmos` yields one or more timeout values. ITRON `RELTIM`, `TMO`, `SYSTIM`, and `TMAX_RELTIM` are the core ABI types.

## Control Flow
`get_tim` calls the kernel and expects success. `dur2reltims` returns zero or more relative-time chunks, omitting zero durations. `dur2tmos` returns at least one timeout, including zero. `with_tmos` calls a provided operation until a non-timeout result or chunks are exhausted. `with_tmos_strong` measures elapsed system time to tolerate spurious timeouts.

## Dependencies
Depends on ITRON ABI, `expect_success`, `MaybeUninit`, `Duration`, and iterator helpers.

## Integration Points
Used by ITRON thread parking and any PAL code that needs to split long durations across kernel timeout maximums.

## Risks
Units are microseconds, so conversion truncates sub-microsecond precision. `with_tmos_strong` uses wrapping subtraction and clamps enormous durations to `SYSTIM::MAX`. The current implementation passes `elapsed.min(TMAX_RELTIM)` to `f`, which is unusual for a remaining-time loop and should be handled carefully by callers.

## Test/Build Signals
The sibling tests cover chunking for zero, normal, maximum, and over-maximum durations. Runtime signals should validate timeout behavior against the kernel clock.
