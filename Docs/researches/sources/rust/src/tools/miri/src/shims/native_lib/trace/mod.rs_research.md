# Research: sources/rust/src/tools/miri/src/shims/native_lib/trace/mod.rs

## Purpose
This module wires together the native-lib tracing implementation and exposes only the child-side public API to the rest of Miri.

## Important APIs/Data Structures
It declares `child`, public `messages`, and `parent` modules, then re-exports `Supervisor`, `init_sv`, and `register_retcode_sv` from `child`. `CALLBACK_STACK_SIZE` is a shared constant used when the supervisor redirects the child into memory-protection helper functions.

## Control Flow
There is no substantial local runtime logic. The module-level routing ensures native-lib callers use the child abstraction while the parent loop and IPC message definitions remain available to sibling modules.

## Dependencies
The file depends on the child, parent, and message modules compiling for the selected tracing implementation. It is selected by `native_lib/mod.rs`, which substitutes `trace/stub.rs` on unsupported host configurations.

## Integration Points
`native_lib/mod.rs` calls the re-exported `Supervisor` API. `child.rs` and `parent.rs` share `CALLBACK_STACK_SIZE` for the temporary stack used by `mempr_on` and `mempr_off`.

## Risks
The stack size must remain large enough for the injected callback helpers. Re-exporting only the child API prevents accidental direct parent usage from higher-level code.

## Test/Build Signals
Build coverage should include supported Linux x86/x86_64 hosts and unsupported hosts that route to the stub module. Runtime signals are inherited from child and parent tracing tests.
