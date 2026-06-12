# Research: sources/valgrind/coregrind/pub_core_libcsetjmp.h

## Purpose
Provides the core-facing include for Valgrind's minimal setjmp/longjmp facility.

## Important APIs/Data Structures
No core-only declarations are added; jump buffer types and functions come from `pub_tool_libcsetjmp.h`.

## Control Flow
Runtime control transfer is handled by the included minimal setjmp/longjmp implementation, used for non-local exits such as signal/dispatcher recovery.

## Dependencies
Depends on `pub_tool_libcsetjmp.h`.

## Integration Points
Used by core and tool code that need low-dependency non-local jumps without full libc setjmp semantics.

## Risks
The facility saves/restores integer registers but not necessarily more. Callers must not assume full platform libc behavior or floating/vector state preservation.

## Test/Build Signals
Architecture builds and non-local control-flow tests should validate register restoration and interaction with signal/dispatcher paths.
