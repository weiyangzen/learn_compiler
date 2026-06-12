# Research: sources/rust/src/tools/miri/tests/pass-dep/libc/libc-pipe.rs

## Purpose

Platform-dependent libc pass test for libc-pipe.rs. It exercises Miri libc shims for filesystem, descriptor, environment, memory, random, or blocking-I/O behavior.

## Important APIs/Data Structures

- Shared/static state: `VAL`: `u8`.
- Important local functions: `main`, `test_pipe`, `test_pipe_threaded`, `test_race`, `test_pipe_array`, `pipe`, `test_pipe2`, `test_pipe_setfl_getfl`, `test_pipe_fcntl_threaded`.
- C ABI/exported functions involved: `main`, `test_pipe`, `test_pipe_threaded`, `test_race`, `test_pipe_array`, `pipe`, `test_pipe2`, `test_pipe_setfl_getfl`, `test_pipe_fcntl_threaded`.
- libc APIs/constants referenced: `pipe`, `pipe2`, `O_NONBLOCK`, `fcntl`, `F_GETFL`, `O_RDONLY`, `O_WRONLY`, `F_SETFL`, `O_RDWR`, `O_CREAT`, `O_EXCL`, `O_NOCTTY`, `O_TRUNC`.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- It spawns Rust threads and uses joins, yields, or deliberate non-joins to exercise scheduling and cleanup behavior.
- Rust declares C ABI functions, builds Rust-side arguments, calls them in unsafe blocks, and validates the post-call values or diagnostics.
- The flow is a sequence of direct OS/libc calls with assertions after each return value, errno/status code, or side effect.
- Local functions visible in this file: `main`, `test_pipe`, `test_pipe_threaded`, `test_race`, `test_pipe_array`, `pipe`, `test_pipe2`, `test_pipe_setfl_getfl`, `test_pipe_fcntl_threaded`.

## Dependencies

- Rust imports include `use std::thread`, `use libc_utils::*`.
- Relies on platform-dependent Miri shims and target filters; behavior can differ by OS, descriptor model, or isolation mode.

## Integration Points

- Integrated as a pass-dep libc test; it checks Miri behavior against libc-like return values, errno, file descriptors, and filesystem state.
- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Uses `static mut` shared state; correctness depends on the modeled synchronization and the test harness controlling interleavings.
- Target gating is essential because OS APIs, errno values, and blocking semantics are not portable.

## Test/Build Signals

- Compiletest directives: `//@ignore-target: windows # No libc pipe on Windows`; `//@compile-flags: -Zmiri-deterministic-concurrency`.
- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
- In-file validation points include `assert_eq!(&buf3, data);`; `assert_eq!(part1[..], data[..part1.len()]);`; `assert_eq!(&buf, b"abcde");`; `assert_eq!(&buf, b"12345");`; `assert_eq!(&buf, b"a");`; `unsafe { assert_eq!(VAL, 1) };`; ...
