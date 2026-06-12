# Research: sources/llvm-project/mlir/lib/Dialect/GPU/Transforms/ParallelLoopMapper.cpp

## Purpose
Maps `scf.parallel` loops to GPU processor IDs by attaching mapping attributes that describe block, thread, sequential, or linear-dim mapping policies.

## Important APIs/data structures
Public APIs include `gpu::getMappingAttrName` and `gpu::setMappingAttr`. Internal concepts include `MappingLevel`, `MappingPolicy`, `Processor`, and helpers `getMappingPolicyFromStr`, `getHardwareIdForMapping`, and the mapping traversal over nested `scf::ParallelOp`.

## Control Flow
`setMappingAttr` verifies the number of processor mappings matches the parallel-loop rank and sets an array attribute. The pass parses the mapping policy option, walks functions, and recursively assigns hardware dimensions according to the selected policy and mapping level.

## Dependencies
Depends on Func, GPU, SCF, AffineMap support, and generated GPU transform pass declarations.

## Integration Points
The emitted `mapping` attribute is consumed by later GPU mapping/lowering passes that translate parallel loops into GPU launch dimensions.

## Risks
The implementation assumes three hardware IDs per level. Invalid policy strings fail pass initialization. Loop ranks larger than available mapping dimensions require policy handling to avoid bad or incomplete attributes.

## Test/build signals
Tests should cover mapping attribute arity validation, policy parsing, nested parallel loops, processor dimension ordering, and pass failure on invalid policy options.
