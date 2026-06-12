# Research: sources/llvm-project/mlir/lib/Conversion/LinalgToStandard/LinalgToStandard.cpp

## Purpose
This file implements the Linalg-to-standard conversion pass for the narrow case where a `linalg::LinalgOp` can be replaced by a library call. It materializes a private `func.func` declaration for the library entry point when needed and rewrites the Linalg operation into a `func.call`.

## Important APIs/data structures
The main rewrite API is `linalg::LinalgOpToLibraryCallRewrite::matchAndRewrite`, registered by `populateLinalgToStandardConversionPatterns`. Helper routines canonicalize memref operand layouts with `makeStridedLayoutDynamic`, collect call signature types with `extractOperandTypes`, and create a `FlatSymbolRefAttr` through `getLibraryCallSymbolRef`. The generated declaration is a `func::FuncOp` marked with `LLVM::LLVMDialect::getEmitCWrapperAttrName()` so later standard-to-LLVM conversion emits a normalized C interface.

## Control flow
The pass builds a `ConversionTarget` for affine, arith, func, memref, and scf plus `ModuleOp`, installs the library-call rewrite, and applies full conversion to the module. For a matching Linalg op, the rewrite asks the op for `getLibraryCallName`, looks up or inserts the callee in the surrounding module, casts memref operands to dynamic strided layouts, and replaces the original op with `func::CallOp`.

## Dependencies
The implementation depends on Affine, Func, LLVM, Linalg, MemRef, and SCF dialect headers. It also relies on Linalg transform infrastructure for the `LinalgOpToLibraryCallRewrite` declaration and on generated conversion pass definitions from `mlir/Conversion/Passes.h.inc`.

## Integration points
The public pattern population function lets other passes compose this rewrite without running the full pass. The pass integrates with the global conversion pass registry through `GEN_PASS_DEF_CONVERTLINALGTOSTANDARDPASS`. The generated wrapper attribute is an explicit integration point with the later Func/LLVM ABI lowering.

## Risks
Only Linalg ops with a non-empty library call name and no results are supported. Signature generation intentionally drops concrete memref layout information, so correctness depends on the later C interface wrapper and on the external library accepting that normalized ABI. The TODOs note missing support for signatures involving indices, captured values, convolution stride, and dilation metadata.

## Test/build signals
Successful builds need the generated pass include and dialect libraries referenced by the conversion library. Behavioral tests should check declaration insertion, reuse of existing symbols, memref cast insertion for non-dynamic layouts, rejection of result-producing ops, and pass failure when full conversion leaves unsupported Linalg operations.
