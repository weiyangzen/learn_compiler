# Research: sources/llvm-project/mlir/include/mlir/Pass/Pass.h

## Purpose
This header defines the core MLIR pass abstraction, typed operation/interface pass bases, pass option/statistic plumbing, dynamic pipeline execution support, and the tracing action used for pass execution.

## Important APIs/Data Structures
- `detail::PassExecutionState` holds the current operation, failure bit, `AnalysisManager`, preserved analyses, and dynamic pipeline executor callback.
- `Pass` is the abstract base with identity, option initialization, textual pipeline printing, statistics, dialect dependencies, failure signaling, analysis access, and cloning.
- `OperationPass<OpT>`, `OperationPass<void>`, and `InterfacePass<InterfaceT>` provide typed scheduling and typed `getOperation` helpers.
- `PassWrapper<PassT, BaseT>` supplies CRTP boilerplate for non-TableGen passes.
- `PassExecutionAction` exposes a pass execution event to MLIR tracing/action infrastructure.

## Control Flow
The pass manager initializes a pass, installs `PassExecutionState`, invokes `runOnOperation`, records preservation, and invalidates analyses accordingly. A running pass can request analyses, mark analyses preserved, signal failure, or schedule a nested dynamic pipeline through `runPipeline`. Typed pass bases restrict scheduling by operation name or interface availability.

## Dependencies
The header depends on action tracing, `AnalysisManager`, pass registry/options, LLVM pointer-int pairs, statistics, optional values, and MLIR operation registration metadata. It relies on `OpPassManager` and `OpToOpPassAdaptor` as friends for execution and cloning internals.

## Integration Points
All MLIR passes derive from these classes directly or from TableGen-generated pass bases. `PassManager` uses the scheduling, cloning, initialization, and failure APIs. Instrumentations can call `signalPassFailure` through the friend relationship in `PassInstrumentation`.

## Risks
Operation passes must not mutate sibling operations or parent state because the pass manager may process operations concurrently. `PassExecutionAction` stores references valid only during the action execution. `clonePass` must copy pass-specific state correctly while option values are copied by the base clone wrapper.

## Test/Build Signals
Tests should cover typed scheduling, interface scheduling, generic pass behavior, option initialization, statistic merging, failure propagation, dynamic pipeline execution, analysis preservation, and pass cloning. Build signals include all generated and hand-written pass classes compiling against these bases.
