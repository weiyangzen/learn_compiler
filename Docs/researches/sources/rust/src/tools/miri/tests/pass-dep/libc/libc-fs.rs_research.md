# Research: sources/rust/src/tools/miri/tests/pass-dep/libc/libc-fs.rs

## Purpose

Platform-dependent libc pass test for libc-fs.rs. It exercises Miri libc shims for filesystem, descriptor, environment, memory, random, or blocking-I/O behavior.

## Important APIs/Data Structures

- Important local functions: `main`, `assert_statx_matches_metadata`, `test_statx_on_file_descriptor`, `test_statx_on_file_path`, `test_statx_empty_path_on_pipe`, `test_file_open_unix_allow_two_args`, `test_file_open_unix_needs_three_args`, `test_file_open_unix_extra_third_arg`, `test_dup_stdout_stderr`, `test_dup`, `test_canonicalize_too_long`, `test_rename`, ...
- C ABI/exported functions involved: `main`, `assert_statx_matches_metadata`, `test_statx_on_file_descriptor`, `test_statx_on_file_path`, `test_statx_empty_path_on_pipe`, `test_file_open_unix_allow_two_args`, `test_file_open_unix_needs_three_args`, `test_file_open_unix_extra_third_arg`, `test_dup_stdout_stderr`, `test_dup`, `test_canonicalize_too_long`, `test_rename`, ...
- Uses `MaybeUninit` to build intentionally partial or low-level ABI inputs without immediate Rust initialization.
- libc APIs/constants referenced: `off_t`, `ftruncate`, `off64_t`, `ftruncate64`, `posix_fallocate`, `posix_fallocate64`, `statx`, `STATX_SIZE`, `STATX_TYPE`, `mode_t`, `S_IFMT`, `S_IFREG`, `STATX_MODE`, `STATX_INO`, `STATX_NLINK`, `STATX_UID`, `STATX_GID`, `STATX_BLOCKS`, ...

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- Rust declares C ABI functions, builds Rust-side arguments, calls them in unsafe blocks, and validates the post-call values or diagnostics.
- The flow is a sequence of direct OS/libc calls with assertions after each return value, errno/status code, or side effect.
- Local functions visible in this file: `main`, `assert_statx_matches_metadata`, `test_statx_on_file_descriptor`, `test_statx_on_file_path`, `test_statx_empty_path_on_pipe`, `test_file_open_unix_allow_two_args`, `test_file_open_unix_needs_three_args`, `test_file_open_unix_extra_third_arg`, `test_dup_stdout_stderr`, `test_dup`, ...

## Dependencies

- Depends on the local Miri test utility module for helper shims such as `miri_genmc_assume`.
- Rust imports include `use std::ffi::{CStr, CString, OsString}`, `use std::fs::{File, canonicalize, create_dir, remove_dir, remove_file}`, `use std::io::{Error, ErrorKind, Write}`, `use std::os::unix::ffi::OsStrExt`, `use std::os::unix::io::AsRawFd`, `use std::path::PathBuf`, `use std::ptr`, `use libc_utils::errno_result`, ...
- Relies on platform-dependent Miri shims and target filters; behavior can differ by OS, descriptor model, or isolation mode.

## Integration Points

- Integrated as a pass-dep libc test; it checks Miri behavior against libc-like return values, errno, file descriptors, and filesystem state.
- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Target gating is essential because OS APIs, errno values, and blocking semantics are not portable.
- Isolation is disabled for this test, so host interaction assumptions must remain narrow and deterministic.

## Test/Build Signals

- Compiletest directives: `//@ignore-target: windows # no libc`; `//@compile-flags: -Zmiri-disable-isolation`.
- Adjacent expected stderr file exists at `sources/rust/src/tools/miri/tests/pass-dep/libc/libc-fs.stderr`.
- Revision/output baselines include `sources/rust/src/tools/miri/tests/pass-dep/libc/libc-fs.stderr`, `sources/rust/src/tools/miri/tests/pass-dep/libc/libc-fs.stdout`.
- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
- In-file validation points include `assert!(mask & libc::STATX_SIZE != 0);`; `assert_eq!(stx.stx_size, expected_size);`; `assert!(mask & libc::STATX_TYPE != 0);`; `assert_eq!((stx.stx_mode as libc::mode_t) & libc::S_IFMT, libc::S_IFREG);`; `assert!(mask & libc::STATX_MODE != 0);`; `assert_ne!((stx.stx_mode as libc::mode_t) & !libc::S_IFMT, 0);`; ...
