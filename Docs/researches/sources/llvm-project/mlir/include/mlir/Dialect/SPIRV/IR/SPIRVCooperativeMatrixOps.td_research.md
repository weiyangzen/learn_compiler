# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/IR/SPIRVCooperativeMatrixOps.td

## Purpose
Defines SPIR-V cooperative matrix extension operations, specifically the KHR cooperative matrix instructions for querying length, loading, storing, and matrix multiply-add.

## Important APIs/Data Structures
The file defines `KHR.CooperativeMatrixLength`, `KHR.CooperativeMatrixLoad`, `KHR.CooperativeMatrixStore`, and `KHR.CooperativeMatrixMulAdd`. Important data structures include `SPIRV_AnyCooperativeMatrix`, `TypeAttrOf<SPIRV_AnyCooperativeMatrix>`, cooperative matrix layout attributes, cooperative matrix operand attributes, optional memory operands, and optional alignment attributes. Load and store declare `AlignmentAttrOpInterface`.

## Control Flow
These are value or memory operations, not control-flow operations. Load reads a cooperative matrix through a pointer and stride; store writes one; mul-add computes `(A x B) + C`; length produces an `i32` count for a cooperative matrix type. The dynamic execution constraints described in the file require all invocations in a scope instance to agree and be active/inactive together.

## Dependencies
The file includes `AlignmentAttrInterface.td` and relies on SPIR-V base definitions already available in the includer context. Availability is constrained to SPIR-V 1.6, extension `SPV_KHR_cooperative_matrix`, and capability `CooperativeMatrixKHR`.

## Integration Points
Load/store builders accept a `spirv::ConstantOp` stride and layout enum, then populate default empty memory/access alignment attributes. Assembly formats expose pointer, stride, layout, optional memory operand, optional alignment, and result/object types. The alignment interface integrates these ops with generic MLIR alignment handling.

## Risks
The file notes that SPIR-V makes `stride` optional but the dialect currently models it as required. Type and dimension constraints for cooperative matrix multiply-add are complex and are not fully expressible in the visible TableGen traits. Alignment and memory operands must serialize in the correct order. Scope, use (`MatrixA`, `MatrixB`, accumulator), and component signedness semantics require careful verifier coverage elsewhere.

## Test/Build Signals
Build signals are generated KHR vendor op classes and alignment interface declarations. Tests should cover parse/print for optional memory/alignment operands, builder defaults, availability gating, cooperative matrix type matching, load/store pointer and stride forms, and mul-add with and without cooperative matrix operand attributes.
