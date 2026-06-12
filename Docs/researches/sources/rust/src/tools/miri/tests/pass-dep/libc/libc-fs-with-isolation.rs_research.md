# Research: sources/rust/src/tools/miri/tests/pass-dep/libc/libc-fs-with-isolation.rs

## Purpose

Platform-dependent libc pass test for libc-fs-with-isolation.rs. It exercises Miri libc shims for filesystem, descriptor, environment, memory, random, or blocking-I/O behavior.

## Important APIs/Data Structures

- Important local functions: `main`.
- libc APIs/constants referenced: `fcntl`, `F_DUPFD`, `readlink`, `EACCES`.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- The flow is a sequence of direct OS/libc calls with assertions after each return value, errno/status code, or side effect.
- Local functions visible in this file: `main`.

## Dependencies

- Rust imports include `use std::fs`, `use std::io::{Error, ErrorKind}`.
- Relies on platform-dependent Miri shims and target filters; behavior can differ by OS, descriptor model, or isolation mode.

## Integration Points

- Integrated as a pass-dep libc test; it checks Miri behavior against libc-like return values, errno, file descriptors, and filesystem state.
- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Target gating is essential because OS APIs, errno values, and blocking semantics are not portable.
- Isolation is disabled for this test, so host interaction assumptions must remain narrow and deterministic.

## Test/Build Signals

- Compiletest directives: `//@ignore-target: windows # File handling is not implemented yet`; `//@compile-flags: -Zmiri-isolation-error=warn-nobacktrace`; `//@normalize-stderr-test: "(stat(x)?)" -> "$$STAT"`.
- Adjacent expected stderr file exists at `sources/rust/src/tools/miri/tests/pass-dep/libc/libc-fs-with-isolation.stderr`.
- Revision/output baselines include `sources/rust/src/tools/miri/tests/pass-dep/libc/libc-fs-with-isolation.stderr`.
- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
- In-file validation points include `assert!(libc::fcntl(1, libc::F_DUPFD, 0) >= 0);`; `assert_eq!(libc::readlink(c"foo.txt".as_ptr(), buf.as_mut_ptr(), buf.len()), -1);`; `assert_eq!(Error::last_os_error().raw_os_error(), Some(libc::EACCES));`; `assert_eq!(err.kind(), ErrorKind::PermissionDenied);`; `assert_eq!(err.raw_os_error(), Some(libc::EACCES));`.
