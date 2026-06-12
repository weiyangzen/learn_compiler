# Research: sources/newlib-cygwin/libgloss/arc/gcrt0.S

## Purpose

`gcrt0.S` is the profiling-enabled ARC startup object. It reuses normal startup and adds the compiler profiling entry stub `__mcount`.

## Important APIs and Data Structures

Important symbols are `PROFILE_SUPPORT`, included `crt0.S`, and `__mcount`. The stub saves argument and temporary registers, passes `blink` to `_mcount_internal`, restores registers, and returns.

## Control Flow

Defining `PROFILE_SUPPORT` changes included startup so it calls `_monstartup` before `main` and `_mcleanup` after. Instrumented functions call `__mcount`, which preserves the calling context while recording a call arc.

## Dependencies

It depends on `crt0.S`, profiling support in `mcount.c`, GCC instrumentation conventions, and ARC register-set conditionals such as `__ARC_RF16__`.

## Integration Points

This object is installed as `gcrt0.o` for specs or links that request gprof-style profiling.

## Risks

Register save coverage must match compiler instrumentation expectations. Profiling adds runtime allocation and file output dependencies through `mcount.c`.

## Test and Build Signals

Build signals are successful assembly of `gcrt0.o`. Runtime signals include generated `gmon.out` data and no corruption of function arguments or return paths under `-pg`.
