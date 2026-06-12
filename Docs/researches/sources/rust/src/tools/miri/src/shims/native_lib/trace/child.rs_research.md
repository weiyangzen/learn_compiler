# Research: sources/rust/src/tools/miri/src/shims/native_lib/trace/child.rs

## Purpose
This file implements the traced-process side of native-library memory tracing. It initializes a supervisor process and wraps FFI calls so Miri heap pages can be protected, observed, and restored.

## Important APIs/Data Structures
`SUPERVISOR` is a global mutex guarding the single active `Supervisor`. `Supervisor` holds IPC channels for trace requests, confirmations, and memory events. `SvInitError` marks setup failure. Public APIs are `Supervisor::is_enabled`, `Supervisor::do_ffi`, unsafe `init_sv`, and `register_retcode_sv`.

## Control Flow
`init_sv` checks Linux Yama ptrace policy, creates IPC channels, records page size, forks, and makes the parent become the supervisor while the child continues as Miri. `do_ffi` locks the supervisor, gathers isolated allocator pages, sends `StartFfi`, waits for confirmation, stops for ptrace setup, protects pages with `PROT_NONE`, runs the native call, restores permissions, signals end of tracing, and receives `MemEvents`.

## Dependencies
The module depends on `ipc_channel`, `nix` fork/ptrace/signal/mman APIs, `IsolatedAlloc`, and the parent supervisor loop.

## Integration Points
`native_lib/mod.rs` calls `Supervisor::do_ffi` around every native call. The parent loop receives `TraceRequest` messages and returns `MemEvents`. `register_retcode_sv` lets the child override the supervisor process exit code.

## Risks
Fork and ptrace require strict safety assumptions around threads and async-signal-safe behavior. Page protection can interfere with unwinding, so the call is wrapped in abort-on-unwind behavior. IPC ordering is critical to avoid deadlocks. Only one traced FFI call can run at a time.

## Test/Build Signals
Signals include Linux x86/x86_64 native-lib tracing tests, ptrace-disabled fallback errors, nested or concurrent FFI serialization, return-code override, page protection restoration, and timeout handling if events are not returned.
