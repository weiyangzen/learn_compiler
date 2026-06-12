# Research: sources/newlib-cygwin/winsup/cygwin/x86_64/mcountFunc.S

## Purpose
Provides profiling entry trampolines for GCC `mcount` and `__fentry__` instrumentation on Cygwin/mingw targets.

## Important APIs/data structures
Exports `_mcount` and `__fentry__`, saves volatile registers, extracts caller/callee return addresses, and calls `__MINGW_USYMBOL(_mcount_private)`.

## Control flow
Each entry creates a frame, saves registers, loads return-address values according to the instrumentation style, reserves Windows x64 shadow space on 64-bit, calls `_mcount_private`, restores registers, and returns.

## Dependencies
Depends on `<_mingw_mac.h>`, GCC instrumentation conventions, Windows x64 calling convention, and `_mcount_private` elsewhere.

## Integration points
Used when profiling/instrumented builds need call-graph hooks.

## Risks
Frame layout assumptions must match compiler prologues; otherwise profiling can corrupt registers/stack or record wrong call arcs.

## Test/build signals
Build signal is profiling support linkage; runtime signal is correct gprof/mcount call graph collection without crashes.
