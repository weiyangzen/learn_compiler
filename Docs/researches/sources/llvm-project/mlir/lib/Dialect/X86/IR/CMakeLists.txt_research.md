# Research: sources/llvm-project/mlir/lib/Dialect/X86/IR/CMakeLists.txt

## Purpose
This CMake file defines the core `MLIRX86Dialect` library, compiling the X86 dialect implementation and linking the LLVM dialect/conversion support needed by intrinsic-oriented operations.

## Important APIs/data structures
- The target is declared with `add_mlir_dialect_library(MLIRX86Dialect X86Dialect.cpp ...)`.
- It depends on generated `MLIRX86IncGen`.
- Public link libraries are MLIRIR, MLIRLLVMCommonConversion, MLIRLLVMDialect, and MLIRSideEffectInterfaces.

## Control Flow
CMake creates the dialect target, attaches the public header root, establishes generated TableGen dependencies, and publishes required link libraries to consumers.

## Dependencies
The source uses generated X86 op/type/interface includes, LLVM dialect types/ops, LLVM conversion support, core IR, and side-effect interfaces.

## Integration Points
Transforms, transform ops, and conversion infrastructure link against `MLIRX86Dialect` to recognize X86 AVX/AVX512/AMX operations and tile types.

## Risks
If new operations require additional interfaces or dialects, this link list must be updated. Missing generated dependencies can cause parallel build races.

## Test/build signals
Compilation of `X86Dialect.cpp` and generated X86 includes is the main build signal. IR parser/verifier tests for X86 ops and AMX tile types validate behavior beyond linking.
