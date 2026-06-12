# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/IR/SPIRVImageOps.td

## Purpose
Defines SPIR-V image operations in MLIR, including sampled image construction/extraction, image read/write/query, sampling with explicit or implicit LOD, projective depth sampling, gather, and fetch.

## Important APIs/Data Structures
The file starts with reusable predicate traits: `SPIRV_ValuesAreContained`, `SPIRV_SampledOperandIs`, `SPIRV_MSOperandIs`, `SPIRV_DimIs`, `SPIRV_DimIsNot`, `SPIRV_NoneOrElementMatchImage`, and `SPIRV_ImageOperandIsPresent`. Concrete ops include `SampledImage`, `ImageDrefGather`, `ImageQuerySize`, `ImageRead`, `ImageWrite`, `Image`, `ImageSampleExplicitLod`, `ImageSampleImplicitLod`, `ImageSampleProjDrefImplicitLod`, and `ImageFetch`. Important attributes are `SPIRV_ImageOperandsAttr` and variadic operand arguments attached to image operands.

## Control Flow
There is no branching, but implicit LOD sampling has execution-order constraints around derivative groups. Read/write/fetch/sample operations use image type metadata to determine valid dimensions, sampling mode, multisampling, coordinate type, result shape, and optional image operands.

## Dependencies
The file includes `SPIRVBase.td`, `SPIRVImageInterfaces.td`, and `SideEffectInterfaces.td`. It depends on image, sampled image, sampler, scalar/vector numeric types, image interfaces for explicit/implicit LOD and fetch ops, and SPIR-V image enum attributes.

## Integration Points
Custom assembly hook `custom<ImageOperands>` parses and prints image operand attributes plus their extra SSA operands. Explicit/implicit LOD and fetch ops declare image-specific interfaces. Type predicate traits integrate image-type fields with generated verification. Some ops declare Shader or ImageQuery/Kernel capability availability.

## Risks
Image ops combine many independent constraints: dimension, arrayed/multisampled state, sampled operand value, image format, coordinate type, result vector width, and optional image operand payloads. The file contains semantic constraints that are hard to encode locally, such as derivative-group ordering and format capabilities for storage images. Optional image operands must stay aligned with variadic `operand_arguments`.

## Test/Build Signals
Build should generate image op classes and image-interface method declarations. Tests should cover custom image operand parsing, sampled-image/image type matching, dimension and multisample predicates, explicit LOD requiring `Lod` or `Grad`, read/write/fetch coordinate/result forms, capability availability, and round trips for variadic image operand arguments.
