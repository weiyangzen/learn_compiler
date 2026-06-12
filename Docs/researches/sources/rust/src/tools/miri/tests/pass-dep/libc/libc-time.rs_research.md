# Research: sources/rust/src/tools/miri/tests/pass-dep/libc/libc-time.rs

## Purpose
Covers Miri libc time shims: clocks, `gettimeofday`, timezone-sensitive `localtime_r`, deduplication across repeated conversions, and sleep/nanosleep timing.

## Important APIs/Data Structures
- Entry points and helpers: `main`, `test_clocks`, `test_posix_gettimeofday`, `create_empty_tm`, `test_localtime_r_gmt`, `test_localtime_r_pst`, `test_localtime_r_epoch`, `test_localtime_r_future_64b`, `test_localtime_r_future_32b`, `test_localtime_r_multiple_calls_deduplication`, `test_nanosleep`.
- Local data structures: no substantial custom types; the test primarily uses standard, libc, or crate-provided types.
- Important called APIs: `libc::CLOCK_MONOTONIC`, `libc::CLOCK_MONOTONIC_COARSE`, `libc::CLOCK_REALTIME`, `libc::CLOCK_REALTIME_COARSE`, `libc::CLOCK_UPTIME_RAW`, `libc::TIMER_ABSTIME`, `libc::c_char`, `libc::c_long`, `libc::clock_gettime`, `libc::clock_nanosleep`, `libc::clockid_t`, `libc::gettimeofday`, `libc::localtime_r`, `libc::nanosleep`, `libc::time_t`, `libc::timespec`, `libc::timeval`, `libc::timezone`, `std/core::collections::HashSet::new`, `std/core::ffi::CStr::from_ptr`, `std/core::ptr::null_mut::`, `std/core::time::`.

## Control Flow
`main` drives the scenario by invoking `test_clocks`, `test_posix_gettimeofday`, `test_localtime_r_gmt`, `test_localtime_r_pst`, `test_localtime_r_epoch`, `any`, `test_localtime_r_multiple_calls_deduplication`, `test_localtime_r_future_32b`, `test_localtime_r_future_64b`, `test_nanosleep`, `absolute`, `relative`. Each helper sets up its local objects, performs the shim/library operation under test, and uses assertions or errno checks to validate the result.

## Dependencies
- Test directives: `//@ignore-target: windows # no libc time APIs on Windows`; `//@compile-flags: -Zmiri-disable-isolation`.
- Source dependencies include local modules `libc_utils`; imports `std::time::{Duration, Instant}`, `std::{env, mem, ptr}`, `libc_utils::errno_check`; external crates/APIs `libc::CLOCK_MONOTONIC, libc::CLOCK_MONOTONIC_COARSE, libc::CLOCK_REALTIME, libc::CLOCK_REALTIME_COARSE, libc::CLOCK_UPTIME_RAW, libc::TIMER_ABSTIME, libc::c_char, libc::c_long, libc::clock_gettime, libc::clock_nanosleep, libc::clockid_t, libc::gettimeofday`.

## Integration Points
- This is a Miri pass-dep libc shim test and integrates with the compiletest-style Miri test harness through its `//@` directives and runtime assertions.
- It uses local libc test utilities for errno conversion, socket address construction, epoll helpers, or repeated I/O loops.

## Risks
- Time tests are vulnerable to host timezone assumptions, 32-bit time range limits, clock availability, and elapsed-time tolerances around sleep shims.
- The source uses `unsafe` blocks or FFI pointers, so pointer validity, initialization, and cleanup are part of the tested contract.
- Platform cfgs and harness target filters are significant; running this outside its intended target can make failures meaningless.

## Test/Build Signals
- Primary pass signal: the file should compile and run to completion under Miri with all `assert!`/`assert_eq!` checks satisfied.
- Build/target signal: the harness must honor the listed ignore/only/revision/compile flags exactly, because many expectations are platform- or configuration-specific.
- Error-signal coverage: expected errno, `ErrorKind`, or Windows last-error values are part of the success criteria, not incidental diagnostics.
- Timing signal: elapsed-time assertions are present and should remain tolerant enough for Miri scheduling while still catching missing waits.
