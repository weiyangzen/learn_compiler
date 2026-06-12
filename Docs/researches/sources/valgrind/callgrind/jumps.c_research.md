# Research: sources/valgrind/callgrind/jumps.c

## Purpose
This module manages jump/call cost centers (`jCC`) that represent arcs between source and target BBCCs.

## Important APIs/Data Structures
It owns static `jcc_hash current_jccs`. Public APIs are `CLG_(init_jcc_hash)`, `CLG_(copy_current_jcc_hash)`, `CLG_(set_current_jcc_hash)`, and `CLG_(get_jcc)`. Internal helpers hash, resize, and allocate `jCC` entries.

## Control Flow
Initialization allocates a per-thread JCC hash. `CLG_(get_jcc)` first checks target and source LRU caches, then searches the hash by `(from, jmp, to)`, and creates a new JCC if none exists. New JCCs are linked both into the source BBCC jump list for dumping and into the hash for lookup.

## Dependencies
It includes `global.h` and relies on BBCC structures, event cost allocation through later lazy paths, and Callgrind statistics.

## Integration Points
`callstack.c` uses `CLG_(get_jcc)` when pushing a non-skipped call. Dumping walks each BBCC's per-jump JCC lists to emit calls, jumps, and conditional jumps.

## Risks
Hash keys use pointer identity and jump index, so stale or mismatched BBCC pointers corrupt arc attribution. `from` may be null only for spontaneous calls, but normal lookup assumes non-null `from` for LRU updates.

## Test/Build Signals
Correct call counts, jump counts, and arc costs in Callgrind output validate JCC lookup and dumping linkage.
