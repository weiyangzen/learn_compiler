# Research: sources/rust/src/tools/miri/src/shims/native_lib/trace/stub.rs

## Purpose
This file is the fallback native-lib tracing implementation for unsupported host configurations. It disables ptrace tracing while preserving serialized FFI execution.

## Important APIs/Data Structures
`SUPERVISOR` is a mutex used only for synchronization. `Supervisor` is an empty public type. `SvInitError` marks unsupported initialization. `Supervisor::is_enabled` always returns false, `Supervisor::do_ffi` runs the closure under the mutex and returns no `MemEvents`, `init_sv` always errors, and `register_retcode_sv` is a no-op.

## Control Flow
Native calls enter `do_ffi`, acquire the global mutex, execute the provided closure, and return `(result, None)`. Initialization never succeeds, so higher-level code knows tracing is unavailable.

## Dependencies
The module only depends on interpreter result helpers and the parent native-lib `MemEvents` type in the return signature.

## Integration Points
`native_lib/mod.rs` uses this module through the same `trace::Supervisor` API as the real tracing implementation. Without tracing, native-lib memory exposure falls back to conservative overapproximation in `call_native_fn`.

## Risks
No actual memory access trace is produced, so all reachable exposed mutable memory may be treated as written and all provenance may be exposed. The mutex still prevents concurrent FFI calls, which is important for shared native-lib state inside Miri.

## Test/Build Signals
Builds on non-Linux or non-x86/x86_64 hosts should select this file. Tests should verify that native FFI still runs without tracing, `is_enabled` is false, initialization reports failure, and concurrent calls are serialized.
