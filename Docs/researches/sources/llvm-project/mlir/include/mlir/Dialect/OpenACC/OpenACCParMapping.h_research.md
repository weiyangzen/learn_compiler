# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenACC/OpenACCParMapping.h

## Purpose
`OpenACCParMapping.h` defines the C++ policy interface for mapping OpenACC parallelism levels (`gang`, `worker`, `vector`, `seq`) onto target-specific parallel dimensions. The supplied default policy maps OpenACC levels to GPU block/thread dimensions.

## Important APIs/Data Structures
- `getGangParLevel(int64_t)` converts OpenACC gang dimension values 1, 2, and 3 into `ParLevel::gang_dim1`, `gang_dim2`, and `gang_dim3`.
- `ACCParMappingPolicy<ParDimAttrT>` is an abstract template with `map()`, convenience accessors for gang/worker/vector/seq, and predicates `isVector`, `isWorker`, `isGang`, and `isSeq`.
- `DefaultACCToGPUMappingPolicy` maps gang dimensions to `blockX/blockY/blockZ`, worker to `threadY`, vector to `threadX`, and seq to the sequential GPU parallel dimension.
- `ACCToGPUMappingPolicy` aliases the GPU-specific policy base.

## Control Flow
Mapping is a dispatch operation: clients provide a `ParLevel`, the policy returns a target parallel dimension attribute. Predicate methods reverse-check attributes during analysis or transformation. Invalid gang dimensions assert before the switch, and unknown enum values call `llvm_unreachable`.

## Dependencies
The header includes `mlir/Dialect/OpenACC/OpenACC.h` for generated `ParLevel` and GPU parallel dimension attributes, `MLIRContext`, and LLVM error-handling support.

## Integration Points
Loop mapping, GPU lowering, tiling, and privatization code can use the policy to avoid embedding a single mapping strategy in every pass. Custom targets can implement the same policy for non-default dimension mapping while preserving OpenACC-level analysis.

## Risks
The default mapping is a convention, not a universal target truth; optimization or target-specific passes must deliberately choose or override it. Assertions in `getGangParLevel` catch invalid dimensions only in assert-enabled builds, so external callers should validate user input earlier. Predicate correctness must stay synchronized with `map()` or reverse analyses can misclassify dimensions.

## Test/Build Signals
C++ compilation validates the inline policy and generated attribute method names. Unit or pass tests should verify the default mapping for every `ParLevel`, gang dimension conversion, and any custom policy behavior used by downstream GPU lowering.
