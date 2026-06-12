# Research: sources/llvm-project/mlir/include/mlir/Dialect/ArmSVE/IR/ArmSVE.td

## Purpose
Defines the MLIR ArmSVE dialect in TableGen, including scalable-vector type constraints, user-facing Arm SVE ops, and intrinsic-style ops used for LLVM IR export.

## Important APIs/Data Structures
`ArmSVE_Dialect`, `SVEVector`, `SVBool`, `SVEPredicate`, `ArmSVE_Op`, and `ArmSVE_IntrOp` are the core TableGen abstractions. The file declares dot/matrix multiply ops such as `sdot`, `smmla`, `udot`, `ummla`, `usmmla`, `bfmmla`, predicate conversion and selection ops, zip ops, scalable masked arithmetic ops, and LLVM intrinsic mappings.

## Control Flow
ODS definitions describe operands, results, traits, assembly formats, and constraints. MLIR TableGen emits operation classes and documentation, while the LLVM IR conversion generator consumes the intrinsic records to lower ArmSVE dialect operations to target intrinsics.

## Dependencies
The file includes `SideEffectInterfaces.td` and `LLVMOpBase.td`, so it depends on MLIR ODS traits, scalable vector constraints, and LLVM intrinsic conversion metadata.

## Integration Points
It is the source of generated ArmSVE op declarations/definitions included by the dialect C++ wrapper and of `ArmSVEConversions.inc` used by export-to-LLVM legalization.

## Risks
Type constraints are architecture-specific and easy to weaken accidentally. Predicate mask conversion between MLIR vector masks and SVE `svbool` semantics is subtle, and mismatched intrinsic names or overloaded signatures break LLVM lowering late in the pipeline.

## Test/Build Signals
Build signals are successful `add_mlir_dialect(ArmSVE ...)`, generated ArmSVE op `.inc` files, generated `ArmSVEConversions.inc`, and dialect documentation. Functional signals are MLIR parser/printer tests and LLVM export tests for SVE scalable vectors and intrinsic calls.
