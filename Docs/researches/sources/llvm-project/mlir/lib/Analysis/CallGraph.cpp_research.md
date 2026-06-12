# Research: sources/llvm-project/mlir/lib/Analysis/CallGraph.cpp

## Purpose
Implements MLIR's nested call graph analysis, including nodes for callable regions, external callers, unknown callees, and edges for calls and nesting.

## Important APIs/data structures
`CallGraphNode` stores a callable region or represents an external/unknown node and supports abstract, call, and child edges. `CallGraph` owns nodes keyed by region plus external and unknown singleton nodes. `computeCallGraph` recursively discovers callables and resolves call operations.

## Control Flow
The constructor makes two passes: first to create callable nodes, second to resolve call edges. Callable operations with regions create or retrieve nodes and child edges under their parent callable; top-level callables get abstract edges from the external caller node. Calls resolve through `SymbolTableCollection` to callable regions or fall back to the unknown callee node. `eraseNode` recursively erases children and removes incoming edges. `print` emits nodes, edges, and SCCs.

## Dependencies
Depends on MLIR operations, symbol tables, call interfaces, support utilities, LLVM SCC iterator, iterator ranges, and raw streams.

## Integration Points
The inliner uses this analysis to process SCCs and resolve concrete call targets. Other interprocedural analyses can use child edges to model nested callables and unknown/external nodes for conservative behavior.

## Risks
Top-level callables are conservatively connected to the external node even when not externally reachable. Only `CallOpInterface` and `CallableOpInterface` patterns are modeled. Unresolved or non-region callables collapse to the unknown callee node.

## Test/build signals
Tests should verify nested callable discovery, child edges, direct call resolution, unknown callees, external abstract edges, node erasure with children, and printed SCC output.
