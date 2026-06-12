# Research: sources/llvm-project/mlir/include/mlir/Dialect/ArmSME/IR/ArmSMEIntrinsicOps.td

## Purpose
This TableGen file defines ArmSME dialect operations that wrap AArch64 SME LLVM intrinsics. These are lower-level intrinsic-facing ops used during conversion toward LLVM IR.

## Important APIs/Data Structures
Type constraints include `MOPPredicate` and `MOPVector`. `ArmSME_IntrOp` subclasses `LLVM_IntrOpBase` with `aarch64_sme_*` intrinsic enum names, immediate argument positions, and overload metadata. Concrete intrinsic ops include `zero`, MOPA/MOPS variants, widening signed/unsigned/mixed MOP variants, horizontal/vertical loads and stores, `str`, horizontal/vertical tile slice read/write, and `cntsd`.

## Control Flow
TableGen emits op classes and LLVM IR conversion metadata. During lowering, high-level ArmSME ops are rewritten into these intrinsic ops, and generated conversion tables map them to LLVM intrinsics with immediate attributes and overloaded operands/results.

## Dependencies
It includes `ArmSME.td` and uses LLVM intrinsic TableGen infrastructure from the base dialect include. It relies on SVE vector/predicate constraints and LLVM pointer types.

## Integration Points
This file bridges ArmSME dialect lowering to LLVM's AArch64 SME intrinsics. Tile allocation and conversion passes provide tile IDs, predicates, pointers, and tile slice indices that these ops require.

## Risks
Immediate argument positions and overloaded operand/result lists must exactly match LLVM intrinsic signatures. Wrong memory effects on load/store wrappers can break optimization legality. Broad vector constraints could allow forms unsupported by the backend.

## Test/Build Signals
Build signals include generation of `ArmSMEIntrinsicOps.*.inc` and `ArmSMEIntrinsicConversions.inc`. Tests should check intrinsic op parsing, verification, and LLVM IR conversion for each intrinsic family.
