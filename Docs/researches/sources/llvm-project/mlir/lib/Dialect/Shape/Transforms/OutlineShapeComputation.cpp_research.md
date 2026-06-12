# Research: sources/llvm-project/mlir/lib/Dialect/Shape/Transforms/OutlineShapeComputation.cpp

## Purpose
This pass outlines dynamic shape computations associated with `shape.with_shape` into private `shape.func` functions and records the mapping in `shape::ShapeMappingAnalysis`. It also rewrites `tensor.dim` into Shape dialect operations so shape computations are represented uniformly.

## Important APIs/data structures
Important helpers include `getInputsOfCluster`, `createFuncFromCluster`, `getOrderedClusters`, and `constructShapeFunc`. `OutlineShapeComputationPass` owns `onlyUsedByWithShapes`, computes clusters of shape-only operations, and updates `ShapeMappingAnalysis::shapeMapping` with `ShapeMappingValue` records containing a `FlatSymbolRefAttr` and input values. `TensorDimOpRewriter` rewrites `tensor.dim %src, %idx` to `shape.get_extent(shape.shape_of %src, %idx)`.

## Control Flow
The pass runs on `ModuleOp` and walks each `func::FuncOp`. First it applies the `TensorDimOpRewriter`. Then it identifies operations recursively used only to compute shapes consumed by `shape.with_shape`. For each `shape.with_shape`, it builds a dependency cluster for the shape value, orders the cluster by function walk order, creates or reuses a private `shape.func`, inserts it into the module symbol table, and records the mapping for the shaped value. It then removes redundant `shape.value_of(shape.with_shape(...))` uses by replacing them with the original value or retargeting their operand. A final greedy rewrite performs cleanup and DCE.

## Dependencies
The pass depends on Func, Shape analysis and IR, Tensor, Passes, `IRMapping`, dialect conversion/greedy rewriting utilities, symbol tables, dense maps/sets, and queues/vectors for graph traversal.

## Integration Points
The produced `shape.func` operations and `ShapeMappingAnalysis` are consumed by downstream shape-function or shape-aware compilation steps. Symbol insertion ensures outlined functions are uniquely named in the module. Rewriting `tensor.dim` gives later Shape passes a shape-dialect representation of dimension queries.

## Risks
The pass mutates IR while manually preserving and repopulating `ShapeMappingAnalysis`, and a comment notes it assumes a single module being compiled. Cluster construction relies on the `onlyUsedByWithShapes` heuristic; misclassification can outline too much or miss required inputs. Reusing functions via `dynShape2ShapeFunc` is keyed by shape SSA value, so equivalent but distinct computations are not deduplicated. Region cloning uses `IRMapping`, so ordering and external input detection must remain correct.

## Test/build signals
Tests should cover outlining of shape computation DAGs, reuse for repeated `shape.with_shape` values, tensor.dim rewriting, symbol uniqueness, cleanup of `shape.value_of`, and analysis contents. Build depends on generated Shape pass declarations and the Shape analysis headers being available.
