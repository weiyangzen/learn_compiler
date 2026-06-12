# Research: sources/rust/src/tools/miri/tests/pass-dep/libc/libc-affinity.rs

## Purpose

Platform-dependent libc pass test for libc-affinity.rs. It exercises Miri libc shims for filesystem, descriptor, environment, memory, random, or blocking-I/O behavior.

## Important APIs/Data Structures

- Important local functions: `null_pointers`, `configure_no_cpus`, `configure_unavailable_cpu`, `large_set`, `get_small_cpu_mask`, `set_small_cpu_mask`, `set_custom_cpu_mask`, `parent_child`, `use_gettid`, `main`.
- Uses `MaybeUninit` to build intentionally partial or low-level ABI inputs without immediate Rust initialization.
- libc APIs/constants referenced: `cpu_set_t`, `cpuset_t`, `CPU_SET`, `CPU_ISSET`, `CPU_ZERO`, `gettid`, `ESRCH`.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- The flow is a sequence of direct OS/libc calls with assertions after each return value, errno/status code, or side effect.
- Local functions visible in this file: `null_pointers`, `configure_no_cpus`, `configure_unavailable_cpu`, `large_set`, `get_small_cpu_mask`, `set_small_cpu_mask`, `set_custom_cpu_mask`, `parent_child`, `use_gettid`, `main`.

## Dependencies

- Rust imports include `use std::mem::{size_of, size_of_val}`, `use libc::{sched_getaffinity, sched_setaffinity}`, `use libc::cpu_set_t`, `use libc::cpuset_t as cpu_set_t`, `use libc_utils::errno_check`.
- Relies on platform-dependent Miri shims and target filters; behavior can differ by OS, descriptor model, or isolation mode.

## Integration Points

- Integrated as a pass-dep libc test; it checks Miri behavior against libc-like return values, errno, file descriptors, and filesystem state.
- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Target gating is essential because OS APIs, errno values, and blocking semantics are not portable.
- Isolation is disabled for this test, so host interaction assumptions must remain narrow and deterministic.

## Test/Build Signals

- Compiletest directives: `//@only-target: linux freebsd # these are Linux/FreeBSD-specific APIs`; `//@compile-flags: -Zmiri-disable-isolation -Zmiri-num-cpus=4`.
- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
- In-file validation points include `assert_eq!(err, -1);`; `assert_eq!(err, -1);`; `assert_eq!(err, -1);`; `assert_eq!(std::io::Error::last_os_error().kind(), std::io::ErrorKind::InvalidInput);`; `assert_eq!(err, -1);`; `assert_eq!(std::io::Error::last_os_error().kind(), std::io::ErrorKind::InvalidInput);`; ...
