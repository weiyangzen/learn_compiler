# Research: sources/llvm-project/mlir/lib/Dialect/ArmSVE/Transforms/LegalizeForLLVMExport.cpp

## Purpose

`LegalizeForLLVMExport.cpp` provides ArmSVE-to-LLVM export legalization patterns and target configuration. It converts high-level ArmSVE ops to LLVM intrinsic dialect ops, handles predicate conversion to/from `svbool`, rewrites `arm_sve.psel`, and gives `vector.create_mask` a preferred lowering to SVE `whilelt`.

## Important APIs/data structures

- `populateArmSVELegalizeForLLVMExportPatterns(const LLVMTypeConverter &, RewritePatternSet &)` registers conversion patterns.
- `configureArmSVELegalizeForExportTarget(LLVMConversionTarget &)` marks intrinsic ops legal and high-level ArmSVE ops illegal.
- One-to-one conversion aliases map ops such as `SdotOp`, `SmmlaOp`, `UdotOp`, `UmmlaOp`, `UsmmlaOp`, `DupQLaneOp`, and scalable masked arithmetic ops to their intrinsic counterparts.
- `SvboolConversionOpLowering<Op, IntrOp>` unrolls conversion to/from `svbool` across leading vector dimensions.
- `PselOpLowering` lowers `arm_sve.psel` through `ConvertToSvboolIntrOp`, `PselIntrOp`, and `ConvertFromSvboolIntrOp`.
- `CreateMaskOpLowering` rewrites suitable scalable 1-D `vector.create_mask` to `WhileLTIntrOp`.

## Control Flow

Pattern population first adds conversion patterns for ArmSVE operations and then adds `CreateMaskOpLowering` with high benefit. The svbool conversion template initializes a zero result vector, extracts each trailing scalable predicate slice, applies the intrinsic conversion, and inserts it into the result. `PselOpLowering` converts the first predicate to `svbool`, casts the index to i32, calls the psel intrinsic, and converts back. Target configuration legalizes intrinsic ops and illegalizes the high-level operations that must be converted.

## Dependencies

The file depends on LLVM common conversion target and pattern infrastructure, ArmSVE IR, ArmSVE transform declarations, LLVM dialect, vector dialect operations, indexing utilities, and pattern matching.

## Integration Points

This file is used by LLVM export pipelines for ArmSVE. It cooperates with `LLVMTypeConverter` and `LLVMConversionTarget` so generic LLVM conversion can proceed after ArmSVE-specific ops have been replaced with LLVM intrinsic dialect ops.

## Risks

`CreateMaskOpLowering` only accepts scalable 1-D masks with base size power-of-two in the range 2 to 16. Svbool conversion assumes the trailing dimension is the predicate slice dimension and rebuilds leading dimensions by extraction/insertion. Target configuration must stay in sync with ArmSVE op definitions; otherwise illegal ops can leak to LLVM export or intrinsic ops can be rejected.

## Test/build signals

Build signals include successful compilation with LLVM common conversion and ArmSVE generated conversion definitions. Test signals include conversion tests for dot/MMLA/scalable masked arithmetic ops, `psel`, `convert_to_svbool`, `convert_from_svbool`, zip/dup ops, and `vector.create_mask` lowering to `arm_sve.intr.whilelt`.
