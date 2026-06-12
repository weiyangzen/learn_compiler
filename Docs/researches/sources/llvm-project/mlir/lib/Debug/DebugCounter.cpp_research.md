# Research: sources/llvm-project/mlir/lib/Debug/DebugCounter.cpp

## Purpose
Implements MLIR debug counters for selectively skipping or allowing action execution by action tag.

## Important APIs/data structures
`DebugCounterOptions` owns `-mlir-debug-counter` and `-mlir-print-debug-counter`. `DebugCounter` exposes `addCounter`, `operator()`, `shouldExecute`, `print`, `registerCLOptions`, `isActivated`, and `applyCLOptions`. Per-tag state tracks current count, skip count, and stop-after count.

## Control Flow
Construction applies parsed command-line options. Each action handler call checks the action tag; unregistered counters execute, while registered counters increment and compare against skip and stop thresholds. Destruction optionally prints sorted counter state to `llvm::dbgs()`.

## Dependencies
Depends on MLIR `Counter.h`, LLVM command-line support, debug streams, formatting, and `ManagedStatic`.

## Integration Points
Registered by `InstallDebugHandler` when debug-counter options are active and no incompatible execution-context debugging mode is enabled.

## Risks
Invalid counter syntax or non-numeric values call `exit(1)` after reporting a command-line error. Negative skip or count values have special always-execute semantics. Counter behavior is tag-string based, so tag renames affect existing debug workflows.

## Test/build signals
Tests should cover `counter-skip=N`, `counter-count=N`, combined skip/count windows, sorted printing, invalid option formats, and activation detection without constructing a handler.
