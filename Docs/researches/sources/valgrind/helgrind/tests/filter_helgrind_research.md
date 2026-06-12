# Research: sources/valgrind/helgrind/tests/filter_helgrind

## Purpose
This Perl filter performs Helgrind-specific post-processing of stderr backtraces after common Valgrind stderr normalization. It keeps stack frames relevant to Helgrind internals or command-line-specified files and collapses unrelated frames.

## Important APIs/Data Structures
`@tool_files` contains `hg_intercepts.c` and `vg_replace_malloc.c`. `massage_backtrace_line()` takes a line, tool files, and command-line file names, removes line numbers for tool files, preserves requested files, and collapses other frames to ellipses.

## Control Flow
The main loop detects backtrace lines beginning with `at` or `by`, massages them, suppresses consecutive ellipses, and prints all non-backtrace lines unchanged.

## Dependencies
It depends on Perl with warnings and strict, and on prior address/filter stages to normalize addresses and generic Valgrind output.

## Integration Points
`filter_stderr` pipes all Helgrind stderr through this script. Test-specific `.vgtest` files can pass source filenames as arguments to preserve frames of interest.

## Risks
Over-aggressive frame collapsing can hide diagnostic regressions. Under-filtering can make expected outputs fragile across compiler and libc versions.

## Test/Build Signals
Stable, compact Helgrind stderr expected files across architectures and compiler builds indicate the filter is doing its job.
