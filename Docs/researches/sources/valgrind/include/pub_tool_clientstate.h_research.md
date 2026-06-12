# Research: sources/valgrind/include/pub_tool_clientstate.h

## Purpose

`pub_tool_clientstate.h` exposes selected client and Valgrind command-line state to tools after core startup has split and normalized arguments.

## Important APIs and Data Structures

The exported globals are `VG_(args_for_client)`, `VG_(args_for_valgrind)`, `VG_(args_for_valgrind_noexecpass)`, `VG_(args_the_exename)`, and `VG_(resolved_exename)`. The two argument lists are `XArray*` instances containing `HChar*` strings and representing NULL-terminated vectors. `args_for_valgrind_noexecpass` counts leading Valgrind arguments that should not be propagated through client `execve`.

## Control Flow

This header has no executable flow. Its documented lifecycle starts in `m_main.main()`, where command-line and config-file inputs are extracted into arrays. Later code reads the arrays to inspect client arguments, Valgrind options, and exec propagation behavior.

## Dependencies

It includes `pub_tool_basics.h` for `VG_`, `Int`, and `HChar`, and `pub_tool_xarray.h` for `XArray`. The comment notes that the xarray public header is required before using the declarations.

## Integration Points

Tools can inspect the client executable and arguments, while core exec handling uses `args_for_valgrind_noexecpass` to decide which Valgrind options are passed to child Valgrind instances. `resolved_exename` integrates with executable resolution and diagnostics.

## Risks

The risks are lifetime and ownership assumptions around global strings, incorrect mutation of shared `XArray` state, and accidentally propagating config-derived arguments to children. Tools should treat these globals as core-owned state unless a core API explicitly permits modification.

## Test and Build Signals

Signals include startup tests with command-line args, `.valgrindrc`, `VALGRIND_OPTS`, and child `execve` cases. Build failures around `XArray` indicate include-order or dependency issues.
