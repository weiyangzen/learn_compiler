# Research: sources/valgrind/callgrind/bbcc.c

## Purpose
This module manages `BBCC` records, which are Callgrind's context-specific cost centers for a basic block.

## Important APIs/Data Structures
It owns `bbcc_hash current_bbccs`. Public APIs include `CLG_(init_bbcc_hash)`, `CLG_(copy_current_bbcc_hash)`, `CLG_(get_current_bbcc_hash)`, `CLG_(set_current_bbcc_hash)`, `CLG_(zero_bbcc)`, `CLG_(forall_bbccs)`, `CLG_(get_bbcc)`, and hot-path `CLG_(setup_bbcc)`. Internal helpers allocate, hash, clone, and insert BBCCs and recursion arrays.

## Control Flow
The module initializes per-thread BBCC tables, creates a first uncontexted BBCC for each BB, clones BBCCs for new contexts or recursion levels, tracks execution counters and jump counters, and uses `setup_bbcc` at the start of each instrumented BB to update the previous block's costs and establish the current context-specific BBCC.

## Dependencies
It includes `global.h`, `costs.h`, and `pub_tool_threadstate.h`. It calls context, function, stack, jump, thread-switch, and cache-simulation helpers declared elsewhere in Callgrind.

## Integration Points
Instrumentation inserts calls to `CLG_(setup_bbcc)`. Dumping traverses BBCCs via `CLG_(forall_bbccs)`. Call stack handling creates JCCs from BBCC pairs.

## Risks
This is hot-path code with many invariants: LRU caches assume initialized BBCC lists, recursion arrays must match function recursion settings, and thread-sharing depends on `--separate-threads`. Underflow handling reconstructs missing calls heuristically.

## Test/Build Signals
Correct profile costs, call arcs, recursion separation, and no assertion failures in instrumented runs are the primary signals. Tests involving instrumentation toggling and unusual control flow are especially relevant.
