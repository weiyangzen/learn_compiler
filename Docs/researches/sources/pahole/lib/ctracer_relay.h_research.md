# Research: sources/pahole/lib/ctracer_relay.h

## Purpose
`ctracer_relay.h` defines the trace-entry record shared by generated ctracer collector code and the kernel relay implementation. It also declares the hook function exported by `ctracer_relay.c`.

## Important APIs/Data Structures
- `struct trace_entry` stores timestamp nanoseconds, a one-bit probe type, a 63-bit function id, and the traced object pointer.
- `ctracer__method_hook()` is called with timestamp, probe type, function id, object pointer, and captured state length.

## Control Flow
The header has no executable logic. It defines the binary prefix placed before serialized object state in relay buffers.

## Dependencies
The file relies on kernel/C compiler support for unsigned long long bitfields. It has no explicit includes.

## Integration Points
`ctracer_relay.c` includes this header and writes `struct trace_entry` instances into relay buffers. Generated collector code is expected to call `ctracer__method_hook()` and provide state length consistent with its generated state-copy function.

## Risks
The bitfield layout for `probe_type` and `function_id` is compiler/ABI-sensitive. Consumers parsing relay data must match the kernel module's layout exactly. `object` is a kernel pointer value and should be treated as an identifier in logs, not as a dereferenceable pointer in user space.

## Test/Build Signals
Kernel module compilation validates the declaration against its implementation and generated callers. Runtime tests should verify entry/exit probe encoding and correct record sizing when object state is appended.
