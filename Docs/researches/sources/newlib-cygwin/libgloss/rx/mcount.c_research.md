# Research: sources/newlib-cygwin/libgloss/rx/mcount.c

## Purpose
This file implements the RX profiling runtime that backs `gcrt0.S` and GCC `-pg` instrumentation. It records call-graph arcs and writes a gprof-style `gmon.out` file.

## Important APIs/Data Structures
Important structures are `struct tostruct`, `enum profiling_state`, `struct gmonparam`, `struct gmon_hdr`, and `struct gmon_cg_arc_record`. Public APIs are `_mcount_internal`, `_monstartup`, and `_mcleanup`.

## Control Flow
`_monstartup` rounds the profiled text range, sizes and allocates arc tables, and enables profiling. `_mcount_internal` ignores recursive/off states, hashes the caller PC, finds or inserts the callee arc, increments counts, and disables profiling on overflow. `_mcleanup` turns profiling off, writes the gmon header and call graph to `gmon.out`, then frees storage.

## Dependencies
It depends on libc allocation/string functions, POSIX-like `open`, `write`, and `close`, `ffs`, and RX startup calls emitted by `gcrt0.S`.

## Integration Points
The assembly `__mcount` hook in `gcrt0.S` feeds caller addresses here. The output format is consumed by gprof-compatible tooling, although histogram and basic-block records are intentionally omitted.

## Risks
The implementation is not thread-safe and has no timer histogram support. Arc-table sizing is heuristic and can enter `GMON_PROF_ERROR` for programs with many call arcs. File I/O failure only prints a diagnostic to descriptor 2.

## Test/Build Signals
Build signals include successful compilation with the target libc headers and link resolution from `gcrt0.o`. Runtime signals are nonempty `gmon.out` call-graph records and graceful behavior when allocation or file creation fails.
