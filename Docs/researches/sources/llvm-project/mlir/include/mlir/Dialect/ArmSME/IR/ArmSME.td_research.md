# Research: sources/llvm-project/mlir/include/mlir/Dialect/ArmSME/IR/ArmSME.td

## Purpose
This TableGen file defines the ArmSME dialect and shared SVE vector/predicate type constraints used by ArmSME operations and intrinsic wrappers.

## Important APIs/Data Structures
`ArmSME_Dialect` defines the `arm_sme` namespace, summary, documentation, dependent dialects (`scf`, `vector`, `memref`), and default attribute printer/parser use. `SVEVector` constrains rank-1 scalable vectors of supported integer and floating types. `SVEPredicate` constrains rank-1 scalable `i1` predicate vectors.

## Control Flow
Other ArmSME TableGen files include this base file, inherit the dialect definition, and reuse the type constraints in op arguments/results. TableGen then emits dialect declarations and docs.

## Dependencies
It includes `mlir/IR/DialectBase.td` and `mlir/Dialect/LLVMIR/LLVMOpBase.td`, using vector type predicates from MLIR's TableGen infrastructure.

## Integration Points
The type constraints are reused by `ArmSMEOps.td` for tile slices and outer products and by `ArmSMEIntrinsicOps.td` for intrinsic operands. Dependent dialect declarations ensure common supporting dialects are loaded.

## Risks
The file has FIXME notes that constraints can allow non-SVE-like vectors such as unsupported element/length combinations. Tightening those constraints can be breaking, while leaving them broad pushes validation burden to later verifiers.

## Test/Build Signals
Build signals are generated dialect declarations and docs. Verifier tests should cover valid/invalid SVE vectors and predicates, and parser tests should confirm dependent dialect use does not require manual loading gaps.
