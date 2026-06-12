# Research: sources/rust/src/tools/miri/tests/pass-dep/libc/libc-fs-symlink.rs

## Purpose

Platform-dependent libc pass test for libc-fs-symlink.rs. It exercises Miri libc shims for filesystem, descriptor, environment, memory, random, or blocking-I/O behavior.

## Important APIs/Data Structures

- Important local functions: `main`, `test_readlink`, `test_nofollow_symlink`.
- libc APIs/constants referenced: `readlink`, `open`, `O_NOFOLLOW`, `O_CLOEXEC`, `ELOOP`.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- The flow is a sequence of direct OS/libc calls with assertions after each return value, errno/status code, or side effect.
- Local functions visible in this file: `main`, `test_readlink`, `test_nofollow_symlink`.

## Dependencies

- Depends on the local Miri test utility module for helper shims such as `miri_genmc_assume`.
- Rust imports include `use std::ffi::CString`, `use std::io::ErrorKind`, `use std::os::unix::ffi::OsStrExt`, `use libc_utils::errno_result`.
- Relies on platform-dependent Miri shims and target filters; behavior can differ by OS, descriptor model, or isolation mode.

## Integration Points

- Integrated as a pass-dep libc test; it checks Miri behavior against libc-like return values, errno, file descriptors, and filesystem state.
- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Target gating is essential because OS APIs, errno values, and blocking semantics are not portable.
- Isolation is disabled for this test, so host interaction assumptions must remain narrow and deterministic.

## Test/Build Signals

- Compiletest directives: `//@ignore-host: windows # creating symlinks requires admin permissions on Windows`; `//@ignore-target: windows # File handling is not implemented yet`; `//@compile-flags: -Zmiri-disable-isolation`.
- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
- In-file validation points include `assert_eq!(&large_buf[..(large_buf.len() - 1)], expected_path);`; `assert_eq!(large_buf.last(), Some(&0xFF));`; `assert_eq!(res, (large_buf.len() - 1) as isize);`; `assert_eq!(small_buf, &expected_path[..small_buf.len()]);`; `assert_eq!(res, small_buf.len() as isize);`; `assert_eq!(err.kind(), ErrorKind::NotFound);`; ...
