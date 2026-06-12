# Research: sources/valgrind/callgrind/dump.c

## Purpose
This module writes Callgrind profile dumps in callgrind format. It prepares output filenames, emits headers and metadata, walks BBCC/JCC data, formats source positions and costs, and updates per-dump totals.

## Important APIs/Data Structures
Important globals include `out_counter`, `out_file`, `cmdbuf`, `CLG_(total_cost)`, `dump_total_cost`, and `CLG_(dumpmap)`. Important internal data includes dump-compression boolean arrays for objects/files/functions/contexts, debug-position caches, `AddrPos`, `AddrCost`, `FnPos`, sorted BBCC arrays, and output filename buffers. Public APIs include `CLG_(get_dump_counter)`, `CLG_(dump_profile)`, and `CLG_(init_dumps)`.

## Control Flow
Dumping starts in `CLG_(dump_profile)`, which initializes file state, increments the part counter, and calls `print_bbccs`. That creates compression/dump caches, selects all threads or the current thread, prepares a sorted BBCC array, opens a dump file, writes the header, prints each function/context and BBCC cost block, emits JCC call/jump records, closes with totals, and records last-dump costs.

## Dependencies
It includes `config.h`, `global.h`, `pub_tool_threadstate.h`, and `pub_tool_libcfile.h`. It depends on event mapping/cost formatting, cache-simulator callbacks, thread iteration/switching, debug-info lookup, command-line options, and Valgrind file APIs.

## Integration Points
Client requests and option-triggered events call `CLG_(dump_profile)`. `callstack.c` triggers dumps around configured functions. Output consumers such as `callgrind_annotate` depend on the emitted format, including `positions:`, `events:`, `summary:`, and `totals:` lines.

## Risks
Format ordering is important: the code notes that `events:` must be the last line before part data for `callgrind_annotate`. Compression tables depend on stable object/file/function/context numbering. Filename generation must handle PID changes and relative output paths. Sorting and aggregation must avoid losing costs still active on call stacks.

## Test/Build Signals
Passing Callgrind output-format tests and successful use by `callgrind_annotate` are key signals. Profiles should contain correct headers, summaries, totals, function sections, call records, and optional thread-specific files.
