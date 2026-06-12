# Research: sources/valgrind/coregrind/pub_core_stacktrace.h

## Purpose
Declares the worker stack-walking API used to collect instruction, stack, and frame pointer traces.

## Important APIs/Data Structures
Exports `VG_(get_StackTrace_wrk)(ThreadId tid_if_known, Addr* ips, UInt n_ips, Addr* sps, Addr* fps, const UnwindStartRegs* startRegs, Addr fp_max_orig)`.

## Control Flow
Callers provide starting registers and buffers. The worker unwinds frames up to `n_ips`, optionally recording SP/FP arrays, using thread ID hints where helpful.

## Dependencies
Includes `pub_tool_stacktrace.h` and `pub_core_basics.h`.

## Integration Points
Feeds `ExeContext` creation, error reports, profiling, xtree, gdbserver diagnostics, and stack-switch handling.

## Risks
Unwinding quality depends on architecture, debuginfo/CFI, frame pointer validity, and bounds such as `fp_max_orig`. NULL optional arrays must be handled correctly.

## Test/Build Signals
Stacktrace tests should cover known threads, unknown thread ID, truncated buffers, SP/FP output, recursion merging interactions, and fallback unwind paths.
