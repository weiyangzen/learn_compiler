# Research: sources/llvm-project/mlir/include/mlir/Dialect/Affine/IR/AffineOps.td

## Purpose
Defines the Affine dialect and its operations for TableGen-generated C++ classes, parsers, printers, verifiers, folders, canonicalizers, and docs.

## Important APIs/data structures
Defines `Affine_Dialect` and operations including `affine.apply`, `for`, `if`, `load`, `store`, `min`, `max`, `parallel`, `prefetch`, `yield`, vector load/store, index linearize/delinearize, `dma_start`, and `dma_wait`. Traits and interfaces include loop-like, region-branch, memory effects, affine memory interfaces, divisibility/range inference, and memref normalization.

## Control flow
Runtime semantics are encoded declaratively: loops own regions and bounds, conditionals use integer sets, memory ops carry affine maps, reductions use atomic RMW kinds, DMA ops use start/wait tag flow, and index ops define linearization/delinearization math.

## Dependencies
Includes Arith base definitions, Affine memory interfaces, control-flow, range/divisibility/type inference, loop-like, and side-effect interfaces.

## Integration points
Generated ops are consumed by all Affine analyses/transforms, lowering pipelines, vectorization, data movement passes, and dialect documentation.

## Risks
This file is a large semantic contract: operand segment ordering, attr names, verifier hooks, custom assembly, and builder defaults must remain synchronized with C++ implementations. DMA and index ops have undefined-behavior assumptions around overlap, basis positivity, and signed index overflow.

## Test/build signals
Extensive MLIR tests should cover parsing/printing, region verification, interfaces, canonicalizers/folders, vector memory ops, DMA operand indexing, and index linearize/delinearize expansion.
