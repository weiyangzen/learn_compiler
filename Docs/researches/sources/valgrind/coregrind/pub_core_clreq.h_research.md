# Research: sources/valgrind/coregrind/pub_core_clreq.h

## Purpose
Defines Valgrind-internal client request codes and a simulated-CPU printf helper used by core/preload code.

## Important APIs/Data Structures
`Vg_InternalClientRequest` enumerates freeres completion, malloc function lookup, internal printf, and IFUNC target registration. `Vg_FreeresToRun` selects GNU C++ and libc freeres execution. `VALGRIND_INTERNAL_PRINTF` wraps `VALGRIND_DO_CLIENT_REQUEST`.

## Control Flow
Code running in the simulated client issues a special client request. The core decodes the request and performs the corresponding internal action.

## Dependencies
Includes `pub_tool_clreq.h` for the client request machinery and uses `va_list` through the included tool contract.

## Integration Points
Connects preload wrappers, freeres handling, malloc replacement setup, IFUNC redirection, and internal logging from client-side code.

## Risks
Request numeric values are historical and must not collide with public/tool requests. The printf helper passes a `va_list` by reference and depends on ABI-compatible handling.

## Test/Build Signals
Tests should exercise freeres exit, malloc replacement discovery, internal printf output, and IFUNC redirection under client request dispatch.
