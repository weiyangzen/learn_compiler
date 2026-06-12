# Research: sources/valgrind/coregrind/pub_core_gdbserver.h

## Purpose
Declares Valgrind's remote gdb/vgdb server integration, including stop policy, break/watchpoints, signal/syscall reporting, instrumentation, and shared vgdb metadata.

## Important APIs/Data Structures
Important APIs include `VG_(gdbserver_prerun_action)`, `VG_(gdbserver_activity)`, `VG_(gdbserver_exit)`, `VG_(gdbserver_point)`, signal/syscall report hooks, monitor commands, and `VG_(instrument_for_gdbserver_if_needed)`. Data structures include `FinishReason`, `VgdbShared32`, `VgdbShared64`, and `VgdbShared`.

## Control Flow
Before client execution, gdbserver may start or stop at configured points. Scheduler/signals/syscalls poll or report events to GDB. Translation can be instrumented for breakpoints and single stepping.

## Dependencies
Includes `pub_tool_gdbserver.h`, `pub_core_options.h`, and `pub_core_threadstate.h`; uses VEX IR types and kernel signal info through included contracts.

## Integration Points
Touches scheduler, translation, signals, syscalls, ptrace permissions, options, monitor commands, and the external `vgdb` process through shared memory/FIFOs.

## Risks
Shared structs must match vgdb expectations across 32/64-bit hosts. Break/watchpoint semantics depend on tool memory tracking. Instrumentation must preserve guest IP when helpers can change it.

## Test/Build Signals
Tests should cover vgdb attach, startup/exit stops, software breakpoints, single-step, signal pass/suppress behavior, syscall stops, monitor commands, and 32/64-bit shared layout.
