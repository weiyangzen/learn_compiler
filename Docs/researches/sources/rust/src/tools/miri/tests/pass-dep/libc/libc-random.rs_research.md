# Research: sources/rust/src/tools/miri/tests/pass-dep/libc/libc-random.rs

## Purpose
Validates Miri shims for Unix entropy APIs, covering `getentropy`, `getrandom` via both syscall and libc wrapper, and FreeBSD/illumos/Solaris `arc4random_buf`.

## Important APIs/Data Structures
- Entry points and helpers: `main`, `test_getentropy`, `test_getrandom`, `test_arc4random_buf`.
- Local data structures: no substantial custom types; the test primarily uses standard, libc, or crate-provided types.
- Important called APIs: `libc::EIO`, `libc::SYS_getrandom`, `libc::c_uint`, `libc::c_void`, `libc::getentropy`, `libc::getrandom`, `libc::size_t`, `libc::syscall`, `std/core::io::Error::last_os_error`, `std/core::ptr`.

## Control Flow
`main` drives the scenario by invoking `test_getentropy`, `not`, `test_getrandom`, `any`, `test_arc4random_buf`. Each helper sets up its local objects, performs the shim/library operation under test, and uses assertions or errno checks to validate the result.

## Dependencies
- Test directives: `//@ignore-target: windows # no libc`; `//@revisions: isolation no_isolation`; `//@[no_isolation]compile-flags: -Zmiri-disable-isolation`.
- Source dependencies include external crates/APIs `libc::EIO, libc::SYS_getrandom, libc::c_uint, libc::c_void, libc::getentropy, libc::getrandom, libc::size_t, libc::syscall`.

## Integration Points
- This is a Miri pass-dep libc shim test and integrates with the compiletest-style Miri test harness through its `//@` directives and runtime assertions.

## Risks
- Randomness tests depend on non-deterministic bytes while also asserting exact errno behavior for invalid sizes, so platform-specific libc semantics and isolation mode are the main risk.
- The source uses `unsafe` blocks or FFI pointers, so pointer validity, initialization, and cleanup are part of the tested contract.
- Platform cfgs and harness target filters are significant; running this outside its intended target can make failures meaningless.

## Test/Build Signals
- Primary pass signal: the file should compile and run to completion under Miri with all `assert!`/`assert_eq!` checks satisfied.
- Build/target signal: the harness must honor the listed ignore/only/revision/compile flags exactly, because many expectations are platform- or configuration-specific.
- Error-signal coverage: expected errno, `ErrorKind`, or Windows last-error values are part of the success criteria, not incidental diagnostics.
