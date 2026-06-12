# Research: sources/newlib-cygwin/libgloss/rx/gcrt0.S

## Purpose
This is the profiled RX startup variant. It enables profiling support around the normal `crt0.S` startup sequence and defines the assembly `__mcount` hook used by compiler-instrumented functions.

## Important APIs/Data Structures
It defines `PROFILE_SUPPORT`, includes `crt0.S`, and exports `__mcount`. `__mcount` saves argument registers, extracts the caller/function address from the stack, calls `__mcount_internal`, and restores registers with `rtsd`.

## Control Flow
Because `PROFILE_SUPPORT` is defined before including `crt0.S`, startup calls `__monstartup(_start, _etext)` before `main` and `__mcleanup` after `main`. Each instrumented function branches to `__mcount`, which records a call arc via the C profiling implementation.

## Dependencies
It depends on `crt0.S`, `mcount.c` symbols `__mcount_internal`, `__monstartup`, and `__mcleanup`, and GCC's RX profiling prologue convention.

## Integration Points
This file is selected when linking with profiling startup objects, connecting compiler `-pg` instrumentation to RX gprof-compatible output.

## Risks
The stack offset used to recover the function address must match GCC-generated profiling code. Profiling changes startup/shutdown behavior and assumes file I/O is available for `gmon.out`.

## Test/Build Signals
Build signals are successful assembly and link with `mcount.c`. Runtime signals are creation of `gmon.out` and plausible call graph records after running a profiled binary.
