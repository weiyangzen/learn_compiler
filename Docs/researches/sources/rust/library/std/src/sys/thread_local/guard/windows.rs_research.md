# Research: sources/rust/library/std/src/sys/thread_local/guard/windows.rs

## Purpose
This file installs the Windows TLS callback used to run Rust-managed TLS destructors and runtime cleanup when a thread or process detaches. Windows has no ordinary per-TLS-value destructor API, so std places a callback in the PE `.CRT$XLB` section.

## Important APIs/Data Structures
`enable()` forces linker retention of `_tls_used` and the `CALLBACK` static. `CALLBACK` is an `unsafe extern "system" fn(*mut c_void, u32, *mut c_void)` placed in `.CRT$XLB`. `tls_callback` dispatches on `DLL_THREAD_DETACH` and `DLL_PROCESS_DETACH`.

## Control Flow
When TLS destructors are needed, `enable()` reads `_tls_used` and `CALLBACK` volatile to prevent dead stripping. At thread or process detach, the loader invokes `tls_callback`; it then runs native destructor lists on `target_thread_local` builds or `key::run_dtors()` on key-based builds, followed by `crate::rt::thread_cleanup()`.

## Dependencies
The file depends on `core::ffi::c_void`, `crate::ptr`, and Windows constants from `crate::sys::c`. It calls into sibling `destructors` or `key` modules through cfg-gated paths.

## Integration Points
`sys/thread_local/mod.rs` selects this guard for all Windows targets. `key/windows.rs` registers destructor-bearing `LazyKey`s and relies on this callback to call `run_dtors()`.

## Risks
Correctness depends on PE linker section behavior and keeping `_tls_used` retained. Running under the Windows loader lock creates deadlock risk for TLS destructors that perform synchronization. Callback execution during process detach may happen while other threads are already terminated.

## Test/Build Signals
There are no direct unit tests. Signals come from Windows std builds, Miri support for the `used` static, TLS destructor behavior, and thread tests that depend on cleanup after thread exit.
