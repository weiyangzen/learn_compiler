# Research: sources/llvm-project/mlir/lib/Conversion/LLVMCommon/ConversionTarget.cpp

## Purpose
This file defines a small reusable conversion target for LLVM dialect lowering.

## Important APIs/data structures
The only implementation is `mlir::LLVMConversionTarget::LLVMConversionTarget(MLIRContext &ctx)`, derived from `ConversionTarget`.

## Control Flow
Construction initializes the base conversion target, marks `LLVM::LLVMDialect` legal, and allows `UnrealizedConversionCastOp` as a legal bridge operation.

## Dependencies
It depends on the LLVM dialect and the conversion target declaration from LLVM common conversion headers.

## Integration Points
Conversion passes can instantiate `LLVMConversionTarget` instead of manually adding LLVM legality and unrealized casts. GPU-to-ROCDL uses it before adding dialect-specific illegality and dynamic legality rules.

## Risks
This target is intentionally permissive for unrealized casts. Passes that require complete cast reconciliation must add further checks or cleanup. It does not itself mark source dialects illegal.

## Test/build signals
Build success verifies the helper is available. Behavioral tests are indirect: conversions using `LLVMConversionTarget` should accept LLVM dialect ops and fail only on explicitly illegal source operations.
