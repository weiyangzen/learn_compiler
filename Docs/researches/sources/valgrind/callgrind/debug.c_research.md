# Research: sources/valgrind/callgrind/debug.c

## Purpose
This module provides debug-printing helpers for Callgrind's internal structures when `CLG_ENABLE_DEBUG` is enabled, and no-op stubs otherwise.

## Important APIs/Data Structures
It prints `BB`, `Context`, `exec_state`, `BBCC`, `EventSet`, cost arrays, `jCC`, call-stack entries, addresses, and current context. It also wraps `VG_(malloc)` in `CLG_(malloc)` for debug logging.

## Control Flow
Debug functions format nested structures with optional indentation, query debug info for addresses, and use event metadata to label cost values. The `#else` branch compiles empty functions with the same names when debugging is disabled.

## Dependencies
It includes `global.h` and `events.h`, and uses Valgrind printing/debug-info APIs.

## Integration Points
Other modules call these helpers inside `CLG_DEBUGIF` blocks while creating BBs, BBCCs, contexts, JCCs, or dumping costs.

## Risks
Debug printers dereference rich internal graphs and rely on invariants such as non-null contexts. A bad call during partially initialized state can assert or crash debug builds.

## Test/Build Signals
Compilation in both debug-enabled and debug-disabled configurations validates symbol availability. Verbose Callgrind runs exercise formatting paths.
