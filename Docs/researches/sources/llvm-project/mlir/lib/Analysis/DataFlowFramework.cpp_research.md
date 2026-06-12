# Research: sources/llvm-project/mlir/lib/Analysis/DataFlowFramework.cpp

## Purpose
Implements core dataflow framework primitives: lattice anchors, program points, analysis states, solver initialization, worklist execution, and dependency propagation.

## Important APIs/data structures
`GenericLatticeAnchor`, `AnalysisState`, `ProgramPoint`, `LatticeAnchor`, `DataFlowSolver`, and `DataFlowAnalysis` are the central types. `AnalysisState::addDependency` records dependent program points and analyses. `ProgramPoint::print` distinguishes before/after operation points and empty blocks.

## Control Flow
`DataFlowSolver::initializeAndRun` enables worklist enqueueing, disables interprocedural mode if the top op is not a symbol table, initializes equivalent lattice anchors, initializes selected analyses, and processes queued `(ProgramPoint, DataFlowAnalysis)` pairs until fixpoint. `propagateIfChanged` calls `onUpdate` only when a state changed. `DataFlowAnalysis` forwards dependency and propagation operations to the solver.

## Dependencies
Depends on dataflow framework headers, MLIR location/operation/symbol/value APIs, LLVM scope-exit utilities, ABI-breaking debug guards, casting, debug logging, and raw streams.

## Integration Points
All dense and sparse dataflow analyses use this solver. Analysis filters allow partial initialization. Custom lattice anchors integrate through `GenericLatticeAnchor` and registration in analyses.

## Risks
Calling `propagateIfChanged` outside a running solver asserts. Interprocedural mode silently becomes disabled when the top op lacks `OpTrait::SymbolTable`. Dependency correctness is essential; missed dependencies prevent reprocessing and stale states.

## Test/build signals
Tests should cover solver fixpoint execution, analysis filtering, dependency re-enqueueing, interprocedural disabling for non-symbol-table roots, anchor printing/locations, and debug-only dependency logging behavior.
