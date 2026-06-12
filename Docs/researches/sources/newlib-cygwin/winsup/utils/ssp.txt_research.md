# Research: sources/newlib-cygwin/winsup/utils/ssp.txt

## Purpose

`ssp.txt` is user-facing documentation for the Single Step Profiler implemented in `ssp.c`. It explains what SSP measures, how to choose address ranges, how to interpret the generated `gmon.out`, and when to use selective profiling and tracing options.

## Important APIs and Data Structures

- The documented command interface is `ssp [options] low_pc high_pc command...`.
- It describes the generated `gmon.out` format as consumable by `gprof`.
- It documents `OutputDebugString("ssp on")` and `OutputDebugString("ssp off")` as the control API between the target program and profiler.
- It names helper tools such as `objdump`, `gprof`, `addr2line`, and trace conversion scripts.

## Control Flow

The document starts with a conceptual overview, then walks through obtaining `.text` section bounds with `objdump`, profiling a whole program, reading `gprof` output as instruction counts rather than time, selectively profiling a function with debug strings, and using verbose, trace, subthread, and DLL options.

## Dependencies

The instructions depend on a Cygwin/Windows environment with debug-enabled binaries, GNU binutils, `gprof`, and target code that can optionally call `OutputDebugString`.

## Integration Points

This file complements `ssp.c` by documenting workflows that are only partially visible in command help. It links profiler output to external analysis tools and source-level target instrumentation.

## Risks

The option names in this older standalone text do not fully match the current short/long option spelling in `ssp.c`; for example, it references combined forms such as `-tc` and `-dll` while the source exposes separate getopt-style options. The examples also reference old 32-bit section output even though `ssp.c` is currently x86_64-only.

## Test and Build Signals

Documentation quality signals include examples that still execute with current `ssp`, option names matching program help, and correct interpretation of `gprof` output. Build signals are indirect: packaging should include this text where users can discover it.
