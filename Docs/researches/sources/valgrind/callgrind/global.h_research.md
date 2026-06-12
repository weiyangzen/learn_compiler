# Research: sources/valgrind/callgrind/global.h

## Purpose
This is Callgrind's central internal header. It collects Valgrind tool headers, command-line option state, statistics, and most core profiling data structures.

## Important APIs/Data Structures
Important structures include `CommandLineOptions`, `Statistics`, `BB`, `BBCC`, `jCC`, `Context`, `InstrInfo`, `CJmpInfo`, `JmpData`, `fn_node`, `file_node`, `obj_node`, `call_entry`, `exec_state`, `thread_info`, hash containers, stack containers, and dump position/cost records. It also defines `SimCost`, `UserCost`, `FullCost`, and `ClgJumpKind`.

## Control Flow
The header describes how runtime modules interact: instrumentation creates or finds `BB`s, execution maps them into context-specific `BBCC`s, calls/jumps create `jCC` arcs, call stack handling updates contexts, and dump code walks these structures.

## Dependencies
It depends on many Valgrind public tool headers plus Callgrind `events.h` and `costs.h`. It sets compile-time switches `CLG_ENABLE_DEBUG` and `CLG_EXPERIMENTAL`.

## Integration Points
Every listed Callgrind implementation file includes this header. It is the contract between symbol lookup, context tracking, event accounting, dumping, and debug printing.

## Risks
Because this header defines shared layout, changes have wide blast radius. Many structures rely on flexible arrays, lazy allocation, and pointer identity in hash keys. Incorrect updates can corrupt hot-path accounting.

## Test/Build Signals
Successful full Callgrind builds and profile output tests are the minimum signals; runtime assertions in debug paths are also important because many invariants are encoded with `CLG_ASSERT`.
