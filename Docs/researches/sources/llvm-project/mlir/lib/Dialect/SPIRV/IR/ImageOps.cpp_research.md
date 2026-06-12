# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/IR/ImageOps.cpp

## Purpose

`ImageOps.cpp` implements custom verification for SPIR-V image operations. It validates image operand attribute semantics and result shape rules that depend on image dimensionality, sampling mode, and operation interfaces.

## Important APIs/data structures

- `isCoreFloat()` recognizes core SPIR-V float scalar types.
- `verifyImageOperands()` validates `ImageOperandsAttr` against trailing operand arguments for bias, LOD, and gradients.
- Verifiers include `ImageDrefGatherOp`, `ImageReadOp`, `ImageWriteOp`, `ImageQuerySizeOp`, `ImageSampleImplicitLodOp`, `ImageSampleExplicitLodOp`, `ImageSampleProjDrefImplicitLodOp`, and `ImageFetchOp`.
- The file uses SPIR-V image interfaces such as `ImplicitLodOpInterface`, `ExplicitLodOpInterface`, `FetchOpInterface`, and `SamplingOpInterface`.

## Control Flow

Image operand verification first handles the absent-attribute case, then rejects mutually exclusive `Lod` and `Grad` bits. It processes operands in SPIR-V bit order: `Bias` is allowed only for implicit-lod sampling ops with scalar float bias and compatible image dimensions; `Lod` is allowed for explicit-lod or fetch ops with float or integer scalar type depending on operation kind; `Grad` requires explicit-lod sampling and two scalar/vector float arguments matching coordinate component counts. After consuming expected operands, it rejects extra arguments.

`ImageQuerySizeOp::verify()` separately checks that the image dimension is allowed, that sampling/sampler flags satisfy SPIR-V restrictions, computes the expected number of result components from dimension and arrayed status, and compares it with the scalar/vector result type.

## Dependencies

The file depends on generated SPIR-V ops and image-related SPIR-V types/enums/interfaces exposed through those headers. It uses MLIR scalar/vector type inspection.

## Integration Points

These verifiers attach to generated image ops and rely on image op interfaces generated for the SPIR-V dialect. They provide semantic validation before lowering or serialization to SPIR-V binary.

## Risks

Several image operand kinds are explicitly left as TODOs and guarded by an assertion for unsupported bits, so newly enabled operands require verifier work. Some capability-dependent rules, such as storage image read/write without format, are noted as needing validation elsewhere.

## Test/build signals

Tests should cover missing image operand attributes with trailing operands, invalid `Lod|Grad`, wrong bias/lod/grad operand types, gradient component mismatches for arrayed images, invalid query dimensions, and query result component mismatches. Build signal is successful compilation into the SPIR-V dialect library.
