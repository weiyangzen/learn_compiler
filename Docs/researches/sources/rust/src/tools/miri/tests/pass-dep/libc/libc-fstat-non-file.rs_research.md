# Research: sources/rust/src/tools/miri/tests/pass-dep/libc/libc-fstat-non-file.rs

## Purpose

Platform-dependent libc pass test for libc-fstat-non-file.rs. It exercises Miri libc shims for filesystem, descriptor, environment, memory, random, or blocking-I/O behavior.

## Important APIs/Data Structures

- Important local functions: `main`, `do_fstat`, `assert_stat_fields_are_accessible`, `test_fstat_socketpair`, `test_fstat_pipe`, `test_fstat_eventfd`, `test_fstat_epoll`.
- Uses `MaybeUninit` to build intentionally partial or low-level ABI inputs without immediate Rust initialization.
- libc APIs/constants referenced: `stat`, `fstat`, `socketpair`, `AF_UNIX`, `SOCK_STREAM`, `S_IFMT`, `S_IFSOCK`, `close`, `pipe`, `S_IFIFO`, `EFD_CLOEXEC`, `EFD_NONBLOCK`, `eventfd`, `epoll_create1`, `EPOLL_CLOEXEC`.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- The flow is a sequence of direct OS/libc calls with assertions after each return value, errno/status code, or side effect.
- Local functions visible in this file: `main`, `do_fstat`, `assert_stat_fields_are_accessible`, `test_fstat_socketpair`, `test_fstat_pipe`, `test_fstat_eventfd`, `test_fstat_epoll`.

## Dependencies

- Rust imports include `use std::mem::MaybeUninit`, `use libc_utils::errno_check`.
- Relies on platform-dependent Miri shims and target filters; behavior can differ by OS, descriptor model, or isolation mode.

## Integration Points

- Integrated as a pass-dep libc test; it checks Miri behavior against libc-like return values, errno, file descriptors, and filesystem state.
- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Target gating is essential because OS APIs, errno values, and blocking semantics are not portable.
- Isolation is disabled for this test, so host interaction assumptions must remain narrow and deterministic.

## Test/Build Signals

- Compiletest directives: `//@ignore-target: windows # No libc fstat on non-file FDs on Windows`; `//@compile-flags: -Zmiri-disable-isolation`.
- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
- In-file validation points include `assert_eq!(res, 0, "fstat failed on fd {}", fd);`; `assert_eq!(`; `assert_ne!(stat.st_mode & !libc::S_IFMT, 0, "socketpair should have permissions");`; `assert_eq!(stat.st_size, 0, "socketpair should have size 0");`; `assert_eq!(stat.st_mode & libc::S_IFMT, libc::S_IFIFO, "pipe should have S_IFIFO mode");`; `assert_ne!(stat.st_mode & !libc::S_IFMT, 0, "pipe should have permissions");`; ...
