# Research: sources/llvm-project/mlir/include/mlir/Dialect/ArmNeon/ArmNeon.td

## Purpose
This TableGen file defines the ArmNeon dialect and its operation set for selected AArch64 NEON intrinsics and vector contraction forms. It maps MLIR operations to LLVM intrinsic names and constrains their vector shapes and element types.

## Important APIs/Data Structures
`ArmNeon_Dialect` defines the `arm_neon` namespace. `NeonVectorOfLength` constrains fixed vectors. Operation base classes include `ArmNeon_IntrOp`, `ArmNeon_OverloadedOneResultIntrOp`, `ArmNeon_OverloadedOperandsWithOneResultIntrOp`, and `ArmNeon_2dOp`. Concrete ops include `SMullOp`, `SdotOp`, `SmmlaOp`, `UmmlaOp`, `UsmmlaOp`, `BfmmlaOp`, and `Sdot2dOp`.

## Control Flow
TableGen generates op declarations and conversion metadata. LLVM intrinsic-backed ops inherit from `LLVM_IntrOpBase`, so lowering can map the MLIR op to the corresponding `aarch64_neon_*` LLVM intrinsic. Traits and type constraints drive verification before lowering.

## Dependencies
The file includes `mlir/Dialect/LLVMIR/LLVMOpBase.td`, side-effect interfaces, and `OpBase.td`. It relies on MLIR vector type predicates and LLVM intrinsic conversion generation configured by the dialect CMake file.

## Integration Points
The dialect integrates with vector contraction lowering patterns declared in `Transforms.h` and transform dialect pattern descriptors in `TransformOps`. Generated LLVM IR conversion tables are used by lowerings to emit target intrinsics.

## Risks
Vector shape and element type constraints must match hardware intrinsic signatures. Typos in summaries do not affect compilation but can degrade generated docs. Intrinsic enum names are derived from mnemonics, so mnemonic changes can break conversion generation.

## Test/Build Signals
Build signals include successful op and LLVM intrinsic conversion generation. Tests should parse/verify each op, reject invalid vector shapes, and check lowering to expected AArch64 NEON LLVM intrinsics.
