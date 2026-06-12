# Research: sources/llvm-project/mlir/include/mlir/Dialect/NVGPU/IR/NVGPUTypes.td

## Purpose
Defines NVGPU dialect types used to represent device async tokens, memory barriers, Tensor Memory Access descriptors, warpgroup matrix descriptors, and warpgroup accumulators.

## Important APIs/data structures
Types include `!nvgpu.device.async.token`, `!nvgpu.mbarrier.group`, `!nvgpu.mbarrier.token`, `!nvgpu.tensormap.descriptor`, `!nvgpu.warpgroup.descriptor`, and `!nvgpu.warpgroup.accumulator`. Parameterized types carry memory spaces, barrier counts, memref tensors, tensor-map enum settings, or vector fragment types.

## Control flow
This is TableGen type declaration only. Generated type classes handle storage, builders, parsing, printing, and accessors used by operations.

## Dependencies
Includes `AttrTypeBase.td` and `NVGPU.td` for dialect and enum attribute definitions.

## Integration points
NVGPU ops use these types as operands/results for async groups, mbarriers, TMA, and WGMMA. Lowering to NVVM/PTX uses the type parameters to choose descriptor encodings and synchronization representations.

## Risks
Type parameters must match PTX object layouts and operation expectations. For example, mbarriers require shared memory and alignment, TMA descriptors represent 128-byte objects, and warpgroup descriptors/accumulators must match fragment layouts.

## Test/build signals
Type TableGen generation and parser/printer round-trips are primary. Op verifier and lowering tests should cover parameterized type compatibility with TMA, mbarrier, and WGMMA operations.
