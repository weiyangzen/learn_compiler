# Research: sources/valgrind/coregrind/pub_core_dispatch.h

## Purpose
Declares the dispatcher interface for running translated guest basic blocks until a scheduler-visible event occurs.

## Important APIs/Data Structures
Exports `VG_(disp_run_translations)` and continuation-point label functions such as `VG_(disp_cp_xindir)` and chain-me entry points.

## Control Flow
The scheduler enters translated host code through `disp_run_translations`. The dispatcher returns two words, usually a translation return code and optional chain target data.

## Dependencies
Includes `pub_core_dispatch_asm.h` for TRC values and `pub_core_basics.h` for address types.

## Integration Points
Bridges scheduler, VEX-generated code, translation table lookup, chaining, signal faults, event checks, and assisted exits.

## Risks
Continuation-point addresses are baked into generated code, so renaming or ABI changes can invalidate translated control flow. Return-code interpretation must stay synchronized with assembly dispatchers.

## Test/Build Signals
Build validates dispatcher declarations against assembly. Runtime tests should exercise fast hits, fast misses, event checks, signals, indirect exits, and chain-me paths.
