# Research: sources/llvm-project/mlir/include/mlir/Analysis/DataFlowFramework.h

## Purpose
`DataFlowFramework.h` defines the generic MLIR data-flow framework. It provides the solver, analysis-state model, lattice anchors, uniqued program points, dependency tracking, analysis loading, and fixed-point scheduling used by sparse and dense analyses.

## Important APIs/Data Structures
`ChangeResult` represents state updates and supports boolean-like `|`, `|=`, and `&` operations. `ProgramPoint` models a position before or after an operation, or an operation without a parent block, and is stored through `StorageUniquer`.

`GenericLatticeAnchor`, `GenericLatticeAnchorBase`, and `LatticeAnchor` generalize where analysis states attach. Built-in anchors include `ProgramPoint *` and `Value`; custom anchor classes use MLIR type IDs and the storage uniquer.

`DataFlowConfig` currently controls interprocedural execution. `DataFlowSolver` owns loaded analyses, the worklist, analysis states, lattice-anchor equivalence classes, and anchor storage. `AnalysisState` owns an anchor and dependent work items. `DataFlowAnalysis` is the abstract base for child analyses and exposes protected helpers for dependencies, propagation, anchor registration, state creation, and program-point creation.

## Control Flow
Clients create a solver, load analyses, optionally configure interprocedural behavior, then call `initializeAndRun`. Loaded analyses initialize dependency graphs and seed states. The solver processes queued `(ProgramPoint *, DataFlowAnalysis *)` work items until fixpoint. When an analysis updates a state, it calls `propagateIfChanged`; changed states enqueue dependent work items through `AnalysisState::onUpdate`.

State lookup and creation are keyed by lattice anchor and state type. Equivalent anchors can be unioned per state type, so lookup first canonicalizes through the equivalence-class leader. Erasing states also updates equivalence classes and moves state storage if a leader is erased.

## Dependencies
The framework depends on core MLIR IR operation/block/value types, `StorageUniquer`, LLVM equivalence classes, hashing, type names, set vectors, and queues. It is intentionally generic and is consumed by more specific headers such as sparse analyses and dense analyses.

## Integration Points
All MLIR data-flow analyses subclass `DataFlowAnalysis`, implement `initialize` and `visit`, and use solver helpers for state access. Consumers query results with `lookupState<StateT>(anchor)` after fixpoint. Custom analyses may define custom `AnalysisState` subclasses and custom `GenericLatticeAnchorBase` anchors.

## Risks
Uninitialized states are part of the contract, so analyses must bail out until dependencies are available. The solver does not know which states a transfer function will update, making dependency correctness the responsibility of each analysis. Equivalent-anchor handling can redirect state storage; incorrect unions can alias unrelated facts. `getTypeID()` is invalid during an analysis constructor because `load` fills it afterward. Several casts and storage-uniquer assumptions are checked only by assertions or disciplined API usage.

## Test/Build Signals
Build signals include template failures for invalid anchors or states and TypeID issues for anonymous-namespace analyses lacking explicit IDs. Runtime tests should cover state creation, lookup, erasure, anchor equivalence, dependency re-enqueueing, filtered initialization, interprocedural configuration, and behavior when analyses leave states uninitialized until solver nudging.
