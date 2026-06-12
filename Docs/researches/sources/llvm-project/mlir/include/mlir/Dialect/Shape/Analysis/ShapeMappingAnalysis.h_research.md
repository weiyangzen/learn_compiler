# Research: sources/llvm-project/mlir/include/mlir/Dialect/Shape/Analysis/ShapeMappingAnalysis.h

## Purpose
Defines an analysis container used with shape computation outlining to preserve mappings from original SSA values to generated shape functions and their operands.

## Important APIs/data structures
- `ShapeMappingValue` stores a `FlatSymbolRefAttr funcSymbol` and the `SmallVector<Value> inputs` passed to that shape function.
- `ShapeMappingAnalysis` owns a `DenseMap<Value, ShapeMappingValue> shapeMapping`.
- `print(raw_ostream &)` emits human-readable mapping information.

## Control flow
`OutlineShapeComputationPass` populates the map while moving shape computation into `shape.func` symbols. Later consumers can query or print the analysis to reconnect transformed values with their outlined shape computations.

## Dependencies
Depends on builtin attributes, `Value`, and LLVM dense map/vector/interleave utilities.

## Integration points
Integrated with Shape dialect transform passes, especially outline-shape-computation. The symbol reference points to generated `shape.func` definitions.

## Risks
The map keys are SSA `Value`s; transformations that replace/erase values without updating the analysis can stale the mapping. The stored `Operation *` is retained only for association and currently unused.

## Test/build signals
Tests should run outline-shape-computation and check emitted analysis mappings. Build signal is compilation of Shape analysis and transform libraries using this header.
