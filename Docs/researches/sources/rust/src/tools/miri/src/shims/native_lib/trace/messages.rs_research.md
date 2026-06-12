# Research: sources/rust/src/tools/miri/src/shims/native_lib/trace/messages.rs

## Purpose
This file defines the serialized IPC protocol between the Miri child process and the native-lib tracing supervisor process.

## Important APIs/Data Structures
`TraceRequest` is the child-to-parent request enum. `StartFfi(StartFfiInfo)` begins tracing for one native call, and `OverrideRetcode(i32)` sets the supervisor's eventual process exit code. `StartFfiInfo` carries accessible Miri heap page addresses and a temporary callback stack pointer. `Confirmation` is the parent-to-child acknowledgement marker.

## Control Flow
The expected traced call sequence is: child sends `StartFfi`, waits for `Confirmation`, raises `SIGSTOP`, performs the FFI call with protected pages, raises `SIGUSR1` to end tracing, and receives `MemEvents` on a separate channel. `OverrideRetcode` may be sent independently but must also be followed by waiting for confirmation.

## Dependencies
The types derive `serde::Serialize` and `serde::Deserialize` so `ipc_channel` can transport them. They reference memory-event types indirectly through the documented protocol in sibling modules.

## Integration Points
`child.rs` constructs and sends these messages. `parent.rs` consumes them through `ChildListener` and drives ptrace behavior.

## Risks
The protocol is order-sensitive and intentionally low-level. Sending messages out of order, skipping confirmation waits, or ending tracing without the signal-based path can deadlock or crash the supervisor.

## Test/Build Signals
Compile tests should cover serde availability. Runtime tracing tests should verify correct start confirmation, end-event delivery, override return code, and failure behavior when setup cannot complete.
