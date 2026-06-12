# Research: sources/rust/src/tools/miri/tests/pass-dep/libc/libc-mem.rs

## Purpose

Platform-dependent libc pass test for libc-mem.rs. It exercises Miri libc shims for filesystem, descriptor, environment, memory, random, or blocking-I/O behavior.

## Important APIs/Data Structures

- Important local functions: `test_memcpy`, `test_strcpy`, `test_memset`, `test_malloc`, `test_calloc`, `test_memalign`, `test_reallocarray`, `test_aligned_alloc`, `aligned_alloc`, `main`.
- C ABI/exported functions involved: `test_memcpy`, `test_strcpy`, `test_memset`, `test_malloc`, `test_calloc`, `test_memalign`, `test_reallocarray`, `test_aligned_alloc`, `aligned_alloc`, `main`.
- libc APIs/constants referenced: `calloc`, `memcpy`, `c_void`, `free`, `malloc`, `strcpy`, `c_char`, `memset`, `realloc`, `posix_memalign`, `EINVAL`, `reallocarray`, `size_t`.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- Rust declares C ABI functions, builds Rust-side arguments, calls them in unsafe blocks, and validates the post-call values or diagnostics.
- The flow is a sequence of direct OS/libc calls with assertions after each return value, errno/status code, or side effect.
- Local functions visible in this file: `test_memcpy`, `test_strcpy`, `test_memset`, `test_malloc`, `test_calloc`, `test_memalign`, `test_reallocarray`, `test_aligned_alloc`, `aligned_alloc`, `main`.

## Dependencies

- Depends on the local Miri test utility module for helper shims such as `miri_genmc_assume`.
- Rust imports include `use std::{mem, ptr, slice}`, `use utils::check_nondet`, `use std::ffi::CStr`.
- Relies on platform-dependent Miri shims and target filters; behavior can differ by OS, descriptor model, or isolation mode.

## Integration Points

- Integrated as a pass-dep libc test; it checks Miri behavior against libc-like return values, errno, file descriptors, and filesystem state.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Pointer exposure/provenance behavior is intentional and fragile; permissive provenance flags or native tracing revisions are semantically relevant.

## Test/Build Signals

- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
- In-file validation points include `assert_eq!(*slc, [1i8, 2, 3]);`; `assert_eq!(*slc, [1i8, 2, 3, 0]);`; `assert_eq!(dest, src);`; `assert_eq!(dest, src);`; `assert_eq!(*dest, 123);`; `assert_eq!(CStr::from_ptr(dest as *const libc::c_char), src.as_ref());`; ...
