# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/Interfaces/SPIRVImageInterfaces.td

## Purpose
Defines TableGen operation interfaces for grouping SPIR-V image operations by common operand access patterns and LOD semantics.

## Important APIs/data structures
- `SPIRV_SampleOpInterface` generates `SamplingOpInterface` with `getSampledImage()` and `getCoordinate()` methods.
- `SPIRV_ExplicitLodOpInterface` and `SPIRV_ImplicitLodOpInterface` derive from the sample interface and mark explicit/implicit LOD sample operations.
- `SPIRV_FetchOpInterface` generates `FetchOpInterface` with `getImage()`.
- Default implementations assume attached ops use standard operand names such as `sampled_image`, `coordinate`, and `image`.

## Control flow
At TableGen time, this file emits C++ interface declarations/definitions. At runtime, passes can dispatch on the generated interfaces and call standard accessors without knowing the exact image op class.

## Dependencies
Depends on `mlir/IR/OpBase.td` and MLIR op-interface generation.

## Integration points
SPIR-V image operation definitions attach these interfaces. WebGPU/SPIR-V legalization, validation, and canonicalization can distinguish fetch versus sample and explicit versus implicit LOD operations.

## Risks
Default method bodies require exact operand accessor names on implementing ops. Renaming operands or attaching the interface to a nonconforming op will produce compile errors or incorrect generated code.

## Test/build signals
TableGen generation and compilation validate method bodies. Op-level tests should check that relevant image operations implement the expected interface and that interface queries return the same operands as direct accessors.
