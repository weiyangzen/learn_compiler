# Research: sources/llvm-project/mlir/include/mlir/Debug/Counter.h

## Purpose

`Counter.h` declares `DebugCounter`, an action handler that selectively skips or permits MLIR actions based on per-action counters.

## Important APIs and Data Structures

`DebugCounter` exposes `addCounter(StringRef, int64_t, int64_t)`, call operator `operator()(function_ref<void()>, const Action &)`, `print(raw_ostream &)`, `registerCLOptions()`, and `isActivated()`. The nested `Counter` tracks `count`, `countToSkip`, and `countToStopAfter`, stored in an `llvm::StringMap<Counter>`.

## Control Flow

For each action, the handler checks the action tag. It skips the configured number of initial occurrences, allows a configured number of executions, and then prevents further executions for that tag. The call operator either invokes the transform or suppresses it based on `shouldExecute`.

## Dependencies

The header includes `mlir/IR/Action.h`, `llvm/ADT/StringMap.h`, and `<string>`. It depends on MLIR action dispatch and LLVM command-line option support in implementation.

## Integration Points

Debug counters plug into `MLIRContext` action handling and are useful for reducing transformations to specific occurrences during debugging or test minimization.

## Risks

Skipping actions changes compiler behavior and can invalidate assumptions in later passes. Counter state is mutable and action handling may occur in multi-threaded contexts, so implementation synchronization matters. Command-line counter parsing must match tag names exactly.

## Test and Build Signals

Build signals include action-handler compilation and command-line option registration. Test signals include skip/count boundaries, printing registered counters, command-line activation, and correct suppression of tagged actions.
