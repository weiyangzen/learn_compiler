# Research: sources/rust/src/tools/miri/tests/pass-dep/shims/gettid.rs

## Purpose
Exercises target-specific thread-id shims across Linux-like, Apple, FreeBSD, NetBSD, OpenBSD, DragonFly, Solaris, illumos, and pthread-created threads.

## Important APIs/Data Structures
- Entry points and helpers: `gettid`, `gettid_linux_like`, `main`.
- Local data structures: no substantial custom types; the test primarily uses standard, libc, or crate-provided types.
- Important called APIs: `libc::EINVAL`, `libc::ESRCH`, `libc::SYS_gettid`, `libc::_lwp_self`, `libc::c_int`, `libc::getpid`, `libc::getthrid`, `libc::gettid`, `libc::pid_t`, `libc::pthread_create`, `libc::pthread_getthreadid_np`, `libc::pthread_join`, `libc::pthread_self`, `libc::pthread_t`, `libc::pthread_threadid_np`, `libc::syscall`, `windows_sys::Win32::Foundation::WAIT_FAILED`, `windows_sys::Win32::System::Threading::`, `windows_sys::Win32::System::Threading::GetCurrentThreadId`, `std/core::ffi::c_void`, `std/core::sync::atomic::`, `std/core::thread::spawn`.

## Control Flow
`main` drives the scenario by invoking `gettid`, `any`, `getpid`, `check`. Each helper sets up its local objects, performs the shim/library operation under test, and uses assertions or errno checks to validate the result. It also creates additional threads or tasks, so synchronization/wakeup order is part of the tested behavior. Atomic operations are intentionally sequenced to expose ordering guarantees rather than only final values.

## Dependencies
- Test directives: `//@ revisions: with_isolation without_isolation`; `//@ [without_isolation] compile-flags: -Zmiri-disable-isolation`.
- Source dependencies include external crates/APIs `libc::EINVAL, libc::ESRCH, libc::SYS_gettid, libc::_lwp_self, libc::c_int, libc::getpid, libc::getthrid, libc::gettid, libc::pid_t, libc::pthread_create, libc::pthread_getthreadid_np, libc::pthread_join`, `windows_sys::Win32::Foundation::WAIT_FAILED, windows_sys::Win32::System::Threading::, windows_sys::Win32::System::Threading::GetCurrentThreadId`.

## Integration Points
- This is a Miri pass-dep platform shim test and integrates with the compiletest-style Miri test harness through its `//@` directives and runtime assertions.
- It binds directly to Windows system APIs through `windows_sys`, so the Rust test doubles as low-level platform-shim coverage.

## Risks
- Thread IDs must be unique and stable while preserving per-platform syscall/API return types; isolation revisions also cover shim behavior with and without host access.
- The source uses `unsafe` blocks or FFI pointers, so pointer validity, initialization, and cleanup are part of the tested contract.
- Platform cfgs and harness target filters are significant; running this outside its intended target can make failures meaningless.

## Test/Build Signals
- Primary pass signal: the file should compile and run to completion under Miri with all `assert!`/`assert_eq!` checks satisfied.
- Build/target signal: the harness must honor the listed ignore/only/revision/compile flags exactly, because many expectations are platform- or configuration-specific.
- Concurrency/async signal: scheduling, wakeups, or atomic ordering are observable parts of the test outcome.
