# Research: sources/llvm-project/mlir/include/mlir/Analysis/DataFlow/DeadCodeAnalysis.h

## Purpose
This header declares dead-code analysis over MLIR's data-flow framework. It tracks executable blocks, executable CFG edges, and live control-flow predecessors using branch, region-branch, callable, and call interfaces.

## Important APIs/Data Structures
`Executable` is an `AnalysisState` that marks a block or edge live and notifies subscribed analyses. `PredecessorState` records known predecessor operations, successor inputs, and whether all predecessors are known. `CFGEdge` is a lattice anchor for a `(from block, to block)` edge with location/printing support. `DeadCodeAnalysis` derives from `DataFlowAnalysis` and declares initialization, visit dispatch, and private routines for calls, branches, region branches, terminators, edge marking, entry marking, and operand constant lookup.

## Control Flow
Initialization walks operations with possible control-flow semantics, initializes symbol callables, and recursively visits nested regions. During visits, the analysis uses constant operand values when available to decide live branch/region successors, marks executable edges and entry blocks, and records predecessor state. Callable and call operations are handled through symbol-table-aware callgraph-like reasoning.

## Dependencies
It depends on `DataFlowFramework.h`, `SymbolTable.h`, control-flow interfaces, `SmallPtrSet`, and `<optional>`. It forward declares call, callable, branch, region-branch, and terminator interfaces.

## Integration Points
This analysis is a prerequisite or precision booster for sparse and dense data-flow analyses. Integer range/divisibility analyses explicitly depend on it and silently no-op without it in the solver context. Constant propagation plus dead-code analysis yields SCCP-like behavior.

## Risks
Unknown callsites or unresolved symbol callables force underdefined predecessor states. Incorrect constant operand interpretation can mark the wrong successor live. Subscriber notification behavior must stay synchronized with solver scheduling or dependent analyses may miss newly live code.

## Test/Build Signals
Tests should cover simple branches, constant-controlled branches, region-branch operations, callable operations, external or unknown callsites, live edge marking, and predecessor inputs. Solver tests should verify dependent analyses are re-invoked when executable states become live.
