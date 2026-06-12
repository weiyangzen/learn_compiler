# Research: sources/valgrind/drd/drd_strmem_intercepts.c

## Purpose
`drd_strmem_intercepts.c` supplies DRD replacements for string/memory routines, specifically by reusing Valgrind's shared string/memory replacement implementation so calls run on the simulated CPU and remain visible to instrumentation.

## Important APIs/Data Structures
The file does not define local functions or structures. It includes `../shared/vg_replace_strmem.c`, which provides the actual replacement implementations.

## Control Flow
Compilation textual-includes the shared replacement source into DRD's intercept library. At runtime, Valgrind redirection uses those replacements for supported string/memory functions such as `strlen` and `strnlen` as noted in the file banner.

## Dependencies
The only direct dependency is the shared Valgrind replacement source. Indirect dependencies come from that included file and its build configuration.

## Integration Points
The replacements ensure string/memory library operations are executed in a way DRD can instrument for memory accesses. This complements the pthread/Qt intercept libraries by covering common libc memory-reading routines.

## Risks
Because the file includes a shared C source directly, changes in `vg_replace_strmem.c` affect DRD without local wrapper code. The local report scope cannot validate all included replacement behavior from this file alone.

## Test/Build Signals
Build signals are successful resolution of the shared include and replacement symbols. Runtime tests should verify that string/memory routines used by client programs still produce expected results and that their memory reads are visible to DRD instrumentation.
