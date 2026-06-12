# Research: sources/newlib-cygwin/libgloss/arc/mcount.c

## Purpose

`mcount.c` implements ARC gprof-style call graph profiling support adapted for a bare-metal/simulator environment.

## Important APIs and Data Structures

Important data structures are `struct tostruct`, `enum profiling_state`, `struct gmonparam`, `struct gmon_hdr`, and `struct gmon_cg_arc_record`. Important APIs are `_mcount_internal`, `_monstartup`, and `_mcleanup`, with helpers `write_call_graph` and `write_gmon`.

## Control Flow

`_monstartup` sizes and allocates profiling tables based on text bounds. Instrumented calls enter `__mcount` from `gcrt0.S`, which calls `_mcount_internal` to update arc counters while guarding against recursion. `_mcleanup` writes `gmon.out` records and frees or finalizes profiling state.

## Dependencies

It depends on stdio, stdlib, string, unistd, fcntl, errno, malloc/calloc, write/open/close, and startup symbols that pass text bounds.

## Integration Points

This file integrates with `gcrt0.S` profiling startup and cleanup and produces data consumable by gprof-like tools.

## Risks

The implementation is not thread-safe and omits timer histograms. Table sizing is heuristic and can overflow for many tiny functions, disabling profiling.

## Test and Build Signals

Build signals are successful link with `gcrt0.o`. Runtime signals include creation of `gmon.out`, valid call graph records, and no profiling recursion or allocation failure warnings.
