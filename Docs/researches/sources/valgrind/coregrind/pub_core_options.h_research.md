# Research: sources/valgrind/coregrind/pub_core_options.h

## Purpose
Declares global command-line option state and helper functions used across the Valgrind core.

## Important APIs/Data Structures
Exports many `VG_(clo_*)` globals for errors, gdbserver, logging, suppressions, tracing, scheduling, debuginfo, redzones, stack sizes, SMC checking, kernel variants, child tracing, and unwinding. Defines enums/masks for `VgVgdb`, `VgdbStopAt`, `FairSchedType`, `SimHint`, `VgSmc`, and `KernelVariant`.

## Control Flow
Option parsing populates these globals. Later subsystems read them to alter reporting, scheduling, signal diagnostics, mapping policy, tracing, debuginfo loading, and child execution.

## Dependencies
Includes `pub_tool_options.h` and `pub_core_xarray.h`.

## Integration Points
Almost every core module imports this header for runtime policy. It directly influences gdbserver, debuginfo, redirection, allocator redzones, address-space minimums, scheduler fairness, and output behavior.

## Risks
Globals create broad coupling and initialization-order sensitivity. Set-mask macros must match enum ordinal values. Changing defaults can alter user-visible behavior across tools.

## Test/Build Signals
Command-line tests should cover option parsing, dynamic options, child tracing filters, gdbserver stop masks, SMC modes, redzone bounds, stack sizes, and debuginfo-related flags.
