# Research: sources/llvm-project/mlir/include/mlir/Transforms/ViewOpGraph.h

## Purpose
Declares the graph visualization pass interface for producing Graphviz representations of operations.

## Important APIs/Data Structures
Generated `GEN_PASS_DECL_VIEWOPGRAPHPASS` declares pass options from `Passes.td`. `createViewOpGraphPass(raw_ostream &os)` creates a pass that writes graph output to a caller-provided stream.

## Control Flow
The pass implementation is expected to walk an operation and emit DOT graph nodes and edges. This header only exposes construction and generated declarations.

## Dependencies
Uses MLIR support aliases, LLVM raw streams, `Pass`, and generated `Passes.h.inc`.

## Integration Points
Tools can instantiate the pass to dump operation graphs for debugging or visualization. Options from `Passes.td` control attributes, result types, label length, data-flow edges, and control-flow edges.

## Risks
The output stream reference must outlive the pass use. Large IR may produce large DOT files. Generated declaration and TableGen definition must stay synchronized.

## Test/Build Signals
Build requires generated pass declarations. Tests should verify DOT output for data-flow edges, control-flow edges, attributes, result types, and label truncation.
