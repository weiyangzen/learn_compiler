# Research: sources/llvm-project/mlir/lib/Analysis/DataFlow/DeadCodeAnalysis.cpp

## Purpose
Implements executable/dead code analysis for MLIR dataflow, tracking live blocks, live CFG edges, region successors, call predecessors, and callable reachability.

## Important APIs/data structures
`Executable` stores block/edge liveness and re-enqueues subscribers on updates. `PredecessorState` tracks known or unknown predecessors plus successor inputs. `CFGEdge` is a generic lattice anchor for control-flow edges. `DeadCodeAnalysis` initializes symbol-callable predecessor states and visits calls, branches, region branches, region terminators, and callable terminators.

## Control Flow
Initialization marks top-level region entry blocks live, handles callable roots as unknown-predecessor entry points, scans symbol tables for public/nested/non-call-used callables, and recursively visits control-flow operations. During visiting, dead parent blocks are skipped. Calls add known callsites or mark unknown predecessors. Branches use constant operand lattices to find a single successor or mark all successors. Region branch operations and terminators mark successor regions/parent points live and record predecessor inputs. Callable terminators propagate return sites back to known callsites.

## Dependencies
Depends on dataflow framework, constant propagation lattice, sparse analysis, MLIR block/operation/symbol/value APIs, call/control-flow interfaces, diagnostics/location support, and LLVM debug utilities.

## Integration Points
Other dense and sparse analyses use `Executable` and `PredecessorState` to avoid propagating through unreachable code and to model interprocedural call/return flow. Constant propagation feeds branch feasibility.

## Risks
If symbol uses cannot be collected, nested callables are conservatively marked as having unknown predecessors. Non-return-like callable terminators force unknown callsite predecessor information. The analysis relies on interface methods for branch successor and region successor precision.

## Test/build signals
Tests should cover constant branch pruning, unknown branch fallback, region-branch entry and terminator successors, public/private symbol callables, non-call symbol uses, external callables, callable returns to callsites, and empty successor regions.
