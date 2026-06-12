# Research: sources/rust/library/std/src/sys/thread_local/guard/solid.rs

## Purpose
This file implements TLS destructor guard registration for SOLID/ASP3. SOLID has an API for registering a TLS destructor, but because it cannot pass an argument and does not cover terminated tasks uniformly, Rust still keeps its own destructor list.

## Important APIs/Data Structures
The only exported function is `enable()`. It uses a `#[thread_local] static REGISTERED: Cell<bool>` to ensure each thread registers once, obtains the current task id, and registers `tls_dtor` with `abi::SOLID_TLS_AddDestructor`.

## Control Flow
`enable()` checks and flips `REGISTERED`; on the first call for a thread it discovers the current SOLID task and registers the local C callback. When SOLID invokes `tls_dtor`, the callback runs Rust's TLS destructor list and then `crate::rt::thread_cleanup()`.

## Dependencies
It depends on SOLID PAL APIs: `crate::sys::pal::abi`, `crate::sys::pal::itron::task`, and `crate::sys::thread_local::destructors`. It also uses `Cell` for per-thread one-time registration.

## Integration Points
This module is selected by `sys/thread_local/mod.rs` for `target_os = "solid_asp3"` in the `guard` module. Native TLS storage uses `destructors::register`, and this guard is what ensures the list is eventually drained.

## Risks
Registration is keyed by the current task id, so incorrect task discovery would cause missing destructors. The callback ignores the SOLID argument, matching the API limitation. Panics in destructors must be handled by the destructor machinery because this callback is `extern "C"`.

## Test/Build Signals
There are no direct tests here. Build confidence comes from SOLID target compilation and runtime tests that exercise `thread_local!` values with `Drop`.
