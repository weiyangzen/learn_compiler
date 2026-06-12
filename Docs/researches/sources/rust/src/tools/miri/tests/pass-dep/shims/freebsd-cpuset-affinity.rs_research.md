# Research: sources/rust/src/tools/miri/tests/pass-dep/shims/freebsd-cpuset-affinity.rs

## Purpose
FreeBSD-only test for `cpuset_getaffinity`, including full and undersized CPU masks with `-Zmiri-num-cpus=256`.

## Important APIs/Data Structures
- Entry points and helpers: `getaffinity`, `get_small_cpu_mask`, `main`.
- Local data structures: no substantial custom types; the test primarily uses standard, libc, or crate-provided types.
- Important called APIs: `libc::CPU_COUNT`, `libc::CPU_LEVEL_WHICH`, `libc::CPU_WHICH_PID`, `libc::ERANGE`, `libc::cpuset_getaffinity`, `libc::cpuset_t`, `std/core::io::Error::last_os_error`, `std/core::mem`, `std/core::mem::MaybeUninit::zeroed`.

## Control Flow
`main` drives the scenario by invoking `getaffinity`, `get_small_cpu_mask`. Each helper sets up its local objects, performs the shim/library operation under test, and uses assertions or errno checks to validate the result.

## Dependencies
- Test directives: `//@only-target: freebsd`; `//@compile-flags: -Zmiri-num-cpus=256`.
- Source dependencies include imports `std::mem`; external crates/APIs `libc::CPU_COUNT, libc::CPU_LEVEL_WHICH, libc::CPU_WHICH_PID, libc::ERANGE, libc::cpuset_getaffinity, libc::cpuset_t`.

## Integration Points
- This is a Miri pass-dep platform shim test and integrates with the compiletest-style Miri test harness through its `//@` directives and runtime assertions.

## Risks
- The small-mask path expects `ERANGE`, so mask-size calculation and CPU-count override integration are critical.
- The source uses `unsafe` blocks or FFI pointers, so pointer validity, initialization, and cleanup are part of the tested contract.
- Platform cfgs and harness target filters are significant; running this outside its intended target can make failures meaningless.

## Test/Build Signals
- Primary pass signal: the file should compile and run to completion under Miri with all `assert!`/`assert_eq!` checks satisfied.
- Build/target signal: the harness must honor the listed ignore/only/revision/compile flags exactly, because many expectations are platform- or configuration-specific.
- Error-signal coverage: expected errno, `ErrorKind`, or Windows last-error values are part of the success criteria, not incidental diagnostics.
