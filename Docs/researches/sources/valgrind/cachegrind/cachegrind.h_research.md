# Research: sources/valgrind/cachegrind/cachegrind.h

## Purpose
`cachegrind.h` exposes Cachegrind client requests that allow an instrumented program to start and stop Cachegrind instrumentation around selected execution regions.

## Important APIs/Data Structures
- `Vg_CachegrindClientRequest` defines ABI-stable request codes beginning at `VG_USERREQ_TOOL_BASE('C','G')`.
- `VG_USERREQ__CG_START_INSTRUMENTATION` starts instrumentation.
- `VG_USERREQ__CG_STOP_INSTRUMENTATION` stops instrumentation.
- `CACHEGRIND_START_INSTRUMENTATION` and `CACHEGRIND_STOP_INSTRUMENTATION` are user-facing macros wrapping `VALGRIND_DO_CLIENT_REQUEST_STMT`.

## Control Flow
Including programs invoke the macros as statements. Under Valgrind/Cachegrind, `cg_main.c` receives the request and toggles instrumentation. Outside Valgrind, the usual `valgrind.h` client-request machinery compiles to a harmless no-op pattern.

## Dependencies
It depends on `valgrind.h` for client-request ABI definitions and macro expansion. The file has a BSD-style license that applies only to this public header.

## Integration Points
The request codes are handled by `cg_handle_client_request()` in `cg_main.c`. Typical use combines `--instr-at-start=no` with explicit start/stop macros to collect a focused Cachegrind profile.

## Risks
- The enum order and values are ABI; existing entries must not be reordered or deleted.
- The `CG_` prefix avoids collisions with Callgrind request names, so new requests should preserve the namespace.
- Client code including both Cachegrind and Callgrind headers depends on these names remaining distinct.

## Test/Build Signals
Signals include successful compilation of client programs including `cachegrind.h`, no conflicts when also including `callgrind.h`, and correct runtime behavior for `CACHEGRIND_START_INSTRUMENTATION` and `CACHEGRIND_STOP_INSTRUMENTATION` under Cachegrind.
