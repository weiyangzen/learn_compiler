# Research: sources/llvm-project/mlir/lib/Conversion/ArithCommon/AttrToLLVMConverter.cpp

## Purpose

This file converts Arith dialect attributes and enum flags into their LLVM dialect equivalents. It is shared support for lowerings that need to preserve fast-math flags, integer overflow flags, rounding modes, and default floating-point exception behavior when moving from Arith to LLVM.

## Important APIs/data structures

- `arith::convertArithFastMathFlagsToLLVM` maps `arith::FastMathFlags` bits to `LLVM::FastmathFlags`.
- `arith::convertArithFastMathAttrToLLVM` converts `arith::FastMathFlagsAttr` to `LLVM::FastmathFlagsAttr`.
- `arith::convertArithOverflowFlagsToLLVM` maps `arith::IntegerOverflowFlags` bits to `LLVM::IntegerOverflowFlags`.
- `arith::convertArithRoundingModeToLLVM` maps `arith::RoundingMode` enum cases to `LLVM::RoundingMode`.
- `arith::convertArithRoundingModeAttrToLLVM` converts rounding mode attributes.
- `arith::getLLVMDefaultFPExceptionBehavior` returns LLVM FP exception behavior `Ignore`.

## Control Flow

Fast-math and overflow conversion functions build an empty LLVM flags value and iterate over explicit Arith-to-LLVM flag pairs, OR-ing in each LLVM flag when the Arith bit enum contains the corresponding source flag. Rounding mode conversion uses a switch over all Arith rounding modes and calls `llvm_unreachable` for impossible fallthrough. Attribute converters extract the source enum value, call the enum converter, and create an LLVM dialect attribute in the same context.

## Dependencies

The file includes `mlir/Conversion/ArithCommon/AttrToLLVMConverter.h`, which supplies Arith and LLVM dialect declarations. It uses MLIR bit enum utilities and LLVM unreachable handling through included headers.

## Integration Points

This file is a utility layer for Arith-to-LLVM-style conversions. Lowering patterns can call it when transferring attributes from Arith ops to LLVM ops, keeping flag semantics centralized instead of duplicating mapping tables.

## Risks

- New Arith or LLVM flags must be added to the mapping tables; otherwise semantics may be silently dropped.
- Rounding mode conversion must stay exhaustive as enum definitions evolve.
- Default FP exception behavior is hard-coded to `Ignore`, so callers needing stricter behavior must override it explicitly.

## Test/build signals

The build target is `MLIRArithAttrToLLVMConversion`. Tests should cover each fast-math flag, combined flags, `nsw`/`nuw` overflow flags, every rounding mode, and default exception behavior. Compile-time failures would reveal enum drift if switches or flag names change.
