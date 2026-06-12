# Research: sources/rust/src/tools/miri/tests/pass-dep/libc/pthread-sync.rs

## Purpose
Exercises pthread mutexes, recursive/errorcheck/normal attributes, static initializers, rwlocks, condition variables, cond attributes, and cross-thread synchronization.

## Important APIs/Data Structures
- Entry points and helpers: `main`, `test_mutex_libc_init_recursive`, `test_mutex_libc_init_normal`, `test_mutex_libc_init_errorcheck`, `test_mutex_libc_static_initializer_recursive`, `test_mutex_libc_static_initializer_errorcheck`, `test_mutex`, `test_rwlock_write`, `test_rwlock_read_no_deadlock`, `test_cond`, `test_condattr`, `test_rwlock`.
- Local data structures: `AbortOnDrop`, `SendPtr`.
- Important called APIs: `libc::CLOCK_MONOTONIC`, `libc::EBUSY`, `libc::EDEADLK`, `libc::EINVAL`, `libc::EPERM`, `libc::PTHREAD_COND_INITIALIZER`, `libc::PTHREAD_ERRORCHECK_MUTEX_INITIALIZER_NP`, `libc::PTHREAD_MUTEX_ERRORCHECK`, `libc::PTHREAD_MUTEX_INITIALIZER`, `libc::PTHREAD_MUTEX_NORMAL`, `libc::PTHREAD_MUTEX_RECURSIVE`, `libc::PTHREAD_RECURSIVE_MUTEX_INITIALIZER_NP`, `libc::PTHREAD_RWLOCK_INITIALIZER`, `libc::clockid_t`, `libc::pthread_cond_broadcast`, `libc::pthread_cond_destroy`, `libc::pthread_cond_init`, `libc::pthread_cond_signal`, `std/core::cell::SyncUnsafeCell`, `std/core::cell::UnsafeCell::new`, `std/core::mem::MaybeUninit`, `std/core::process::abort`.

## Control Flow
`main` drives the scenario by invoking `test_mutex`, `test_mutex_libc_init_recursive`, `test_mutex_libc_init_normal`, `test_mutex_libc_init_errorcheck`, `test_mutex_libc_static_initializer_recursive`, `test_mutex_libc_static_initializer_errorcheck`, `test_cond`, `test_condattr`, `test_rwlock`, `test_rwlock_write`, `test_rwlock_read_no_deadlock`. Each helper sets up its local objects, performs the shim/library operation under test, and uses assertions or errno checks to validate the result. It also creates additional threads or tasks, so synchronization/wakeup order is part of the tested behavior.

## Dependencies
- Test directives: `//@ignore-target: windows # No pthreads on Windows`; `//@compile-flags: -Zmiri-deterministic-concurrency`.
- Source dependencies include imports `std::cell::SyncUnsafeCell`, `std::mem::MaybeUninit`, `std::{mem, ptr, thread}`; external crates/APIs `libc::CLOCK_MONOTONIC, libc::EBUSY, libc::EDEADLK, libc::EINVAL, libc::EPERM, libc::PTHREAD_COND_INITIALIZER, libc::PTHREAD_ERRORCHECK_MUTEX_INITIALIZER_NP, libc::PTHREAD_MUTEX_ERRORCHECK, libc::PTHREAD_MUTEX_INITIALIZER, libc::PTHREAD_MUTEX_NORMAL, libc::PTHREAD_MUTEX_RECURSIVE, libc::PTHREAD_RECURSIVE_MUTEX_INITIALIZER_NP`.

## Integration Points
- This is a Miri pass-dep libc shim test and integrates with the compiletest-style Miri test harness through its `//@` directives and runtime assertions.

## Risks
- The file intentionally stresses deterministic scheduling, raw pointer sharing, and cleanup-on-drop; deadlocks or wrong pthread error codes are the highest-risk regressions.
- The source uses `unsafe` blocks or FFI pointers, so pointer validity, initialization, and cleanup are part of the tested contract.
- Platform cfgs and harness target filters are significant; running this outside its intended target can make failures meaningless.

## Test/Build Signals
- Primary pass signal: the file should compile and run to completion under Miri with all `assert!`/`assert_eq!` checks satisfied.
- Build/target signal: the harness must honor the listed ignore/only/revision/compile flags exactly, because many expectations are platform- or configuration-specific.
- Concurrency/async signal: scheduling, wakeups, or atomic ordering are observable parts of the test outcome.
