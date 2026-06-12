# Research: sources/llvm-project/mlir/include/mlir/Analysis/CallGraph.h

## Purpose
This header declares MLIR's multi-level call graph analysis. It models callable regions, call edges, nesting/child edges, external callers, and unknown callees for IR implementing `CallOpInterface` and `CallableOpInterface`.

## Important APIs/Data Structures
`CallGraphNode` represents a callable region or special external node. Nested `CallGraphNode::Edge` distinguishes `Abstract`, `Call`, and `Child` edges and exposes kind predicates and target access. `CallGraph` owns a map from regions to nodes, plus special `externalCallerNode` and `unknownCalleeNode`. Public APIs include node lookup/creation, resolving callables with `SymbolTableCollection`, erasing nodes, iteration, printing, and dumping. LLVM `GraphTraits` specializations support generic graph traversal.

## Control Flow
Constructing a `CallGraph` from a top-level operation scans callable regions and call-like operations. Nodes are created per callable region; child edges model nested callable regions; call edges model direct calls; unresolved or external references point to special nodes. Clients can resolve a specific call using a symbol table, iterate nodes, or traverse through LLVM graph utilities.

## Dependencies
It depends on MLIR support types, LLVM graph traits, `MapVector`, `PointerIntPair`, `SetVector`, and forward-declared MLIR call interfaces, operations, regions, and symbol-table collection.

## Integration Points
The call graph integrates with analyses and transformations that need interprocedural structure, including dense data-flow analysis, dead-code analysis, and callgraph-aware passes.

## Risks
Resolution accuracy depends on operation interfaces and symbol table visibility. Unknown or indirect callees are represented conservatively through special nodes. Erasing nodes requires graph consistency, especially when child or call edges refer to the node.

## Test/Build Signals
Tests should construct modules with direct calls, nested callables, unresolved calls, and external references; verify edge kinds, special nodes, resolution results, iteration, printing, and graph-traversal compatibility.
