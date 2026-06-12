# Research: sources/llvm-project/mlir/lib/Analysis/DataFlow/SparseAnalysis.cpp

## Purpose
Implements shared sparse forward and backward dataflow mechanics over SSA values, CFG edges, callables, calls, and region-branch forwarding.

## Important APIs/data structures
`AbstractSparseLattice` re-enqueues use-def subscribers on updates. `AbstractSparseForwardDataFlowAnalysis` maps operands to result lattices and block arguments. `AbstractSparseBackwardDataFlowAnalysis` maps result/argument liveness or other backward facts to operands. Both register `CFGEdge` anchors and use `Executable` states.

## Control Flow
Forward initialization marks top-level entry block arguments as entry states and recursively visits all SSA owners. Forward operation visits skip dead blocks, special-case region-branch results and call results, subscribe to operand lattices, and invoke concrete transfer hooks. Forward block visits propagate predecessor operands to block arguments through live CFG edges. Backward visits skip dead blocks, propagate successor block arguments back to branch operands, callable entry arguments back to call operands, return operands back to call results, and region successor inputs back to operands.

## Dependencies
Depends on sparse analysis headers, dead-code analysis, dataflow framework, MLIR attributes/operations/regions/symbol tables/values, call/control-flow interfaces, and LLVM utilities.

## Integration Points
Constant propagation, integer range/divisibility, strided metadata, and liveness analyses inherit these mechanisms. Dead-code analysis supplies live block/edge information; predecessor states provide call and region-flow precision.

## Risks
Precision depends on interface forwarding metadata for branches, calls, and region branches. Non-forwarded operands are delegated to hooks and may be conservatively treated as entry/exit states. Interprocedural behavior depends on solver configuration and known callsites.

## Test/build signals
Tests should cover forward value propagation, backward value propagation, block argument forwarding, non-forwarded branch/call operands, region successor mappings, external call fallbacks, dead edge skipping, and dependency re-enqueueing.
