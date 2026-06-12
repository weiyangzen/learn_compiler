# Research: sources/llvm-project/mlir/lib/Transforms/ViewOpGraph.cpp

## Purpose
Implements the ViewOpGraph pass and `Region::viewGraph` helpers that render MLIR operations, regions, CFG order, and SSA dataflow as Graphviz DOT. It is a visualization/debugging utility rather than a semantic transform.

## Important APIs/data structures
Important APIs and structures include `createViewOpGraphPass`, `PrintOpPass`, `ViewOpGraphPassBase`, `Region::viewGraph`, `Node`, `DataFlowEdge`, `AttributeMap`, `valueToNode`, delayed `dataFlowEdges`, and formatting helpers for labels, attributes, ports, and clusters.

## Control Flow
The pass initializes a stable operation-name-to-color map, emits a DOT graph, recursively processes operations/regions/blocks into nodes or clusters, records SSA value producers, delays dataflow edge emission until all nodes are known, and optionally emits control-flow/order edges. `Region::viewGraph` writes a temporary DOT file and asks LLVM graph display support to open it.

## Dependencies
Depends on MLIR IR block/operation/type/attribute printing, pass infrastructure, indented streams, LLVM GraphWriter/DisplayGraph utilities, formatting helpers, and generated pass declarations from `Passes.h.inc`.

## Integration Points
Integrated as a transform pass and as convenience methods on `Region`. It connects MLIR textual printing to Graphviz record labels and uses pass options such as attribute printing, result type printing, label length, and edge toggles from the generated pass base.

## Risks
Risks include malformed DOT if labels or ports are not escaped, missing dataflow producers for values defined outside the visualized scope, huge graphs from large IR, attribute truncation hiding relevant detail, and platform dependence of external Graphviz display support.

## Test/build signals
Build signals are successful generation of transform pass declarations and linkage against LLVM graph support. Test signals should compare DOT output for nested regions, block arguments, attributes including large elements, result type labels, dataflow edges, control-flow edges, and `viewGraph` file/display plumbing where available.
