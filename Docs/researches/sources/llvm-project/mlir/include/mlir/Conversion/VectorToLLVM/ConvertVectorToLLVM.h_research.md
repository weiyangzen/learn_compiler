# Research: sources/llvm-project/mlir/include/mlir/Conversion/VectorToLLVM/ConvertVectorToLLVM.h

## Purpose

`ConvertVectorToLLVM.h` declares pattern population and interface registration for lowering Vector dialect operations to the LLVM dialect.

## Important APIs and Data Structures

The main API is `populateVectorToLLVMConversionPatterns(const LLVMTypeConverter &, RewritePatternSet &, bool reassociateFPReductions = false, bool force32BitVectorIndices = false, bool useVectorAlignment = false)`. The dialect interface hook is `vector::registerConvertVectorToLLVMInterface(DialectRegistry &)`.

## Control Flow

Clients configure an LLVM type converter, populate vector-to-LLVM patterns with lowering options, and apply dialect conversion. Generic convert-to-LLVM flows can discover vector lowering via the registered interface.

## Dependencies

The header includes `mlir/Transforms/DialectConversion.h` and forward-declares `LLVMTypeConverter`. Semantic dependencies include Vector, LLVM dialect, dialect registry, and conversion options for reductions, vector indices, and alignment.

## Integration Points

The API backs the pass declaration in `ConvertVectorToLLVMPass.h` and is a common late-stage lowering hook for vectorized MLIR pipelines.

## Risks

Floating-point reassociation changes numerical behavior. Forcing 32-bit vector indices assumes index ranges fit. Vector alignment settings affect load/store ABI and can be invalid if accesses are not naturally aligned.

## Test and Build Signals

Build signals include pattern and interface registration compilation. Test signals include vector operations lowering to LLVM with option-sensitive behavior for reductions, indices, and load/store alignment.
