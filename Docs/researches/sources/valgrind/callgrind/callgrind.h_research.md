# Research: sources/valgrind/callgrind/callgrind.h

## Purpose
This public header exposes Callgrind client requests to instrumented programs. It lets clients dump/zero stats, toggle collection, and start or stop instrumentation from source code.

## Important APIs/Data Structures
The exported ABI is `Vg_CallgrindClientRequest`, whose enum values start at `VG_USERREQ_TOOL_BASE('C','T')`. Public macros are `CALLGRIND_DUMP_STATS`, `CALLGRIND_DUMP_STATS_AT(pos_str)`, `CALLGRIND_ZERO_STATS`, `CALLGRIND_TOGGLE_COLLECT`, `CALLGRIND_START_INSTRUMENTATION`, and `CALLGRIND_STOP_INSTRUMENTATION`.

## Control Flow
Each macro expands to `VALGRIND_DO_CLIENT_REQUEST_STMT` with a Callgrind request code and up to one argument. When running under Valgrind/Callgrind, the tool handles the request; otherwise the Valgrind client-request mechanism makes it safe for normal execution.

## Dependencies
The header depends on `valgrind.h`. It is separately BSD-licensed while the rest of Callgrind is GPL-licensed.

## Integration Points
Client programs include this file. The Callgrind tool runtime must interpret the enum request values consistently with this ABI.

## Risks
The file warns not to reorder or delete enum entries because they are an exported ABI. The historical `('C','T')` tool code must remain unchanged despite the current Callgrind name.

## Test/Build Signals
Builds validate header syntax. Runtime client-request tests should verify that each macro reaches the expected Callgrind behavior.
