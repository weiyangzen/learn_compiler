# Research: sources/llvm-project/mlir/include/mlir/Dialect/Quant/IR/CMakeLists.txt

## Purpose
Defines TableGen and documentation generation for Quant dialect IR.

## Important APIs/Data Structures
Uses `add_mlir_dialect(QuantOps quant)` to generate operation/dialect declarations from Quant TableGen files. It also sets `LLVM_TARGET_DEFINITIONS` to `QuantDialectBytecode.td` and creates `MLIRQuantDialectBytecodeIncGen` for bytecode reader/writer support.

## Control Flow
CMake configuration first registers dialect generation, then dialect docs, then bytecode TableGen output. The order establishes generated include availability for C++ compilation.

## Dependencies
Depends on `QuantOps.td`, `QuantBase.td`, type definitions, and `QuantDialectBytecode.td`.

## Integration Points
Feeds generated Quant op headers, dialect declarations, bytecode include files, and dialect documentation into the MLIR build.

## Risks
Changing target names or target definitions can break include names expected by `Quant.h` and bytecode implementation files. Bytecode target drift can cause parser/printer and serialized IR incompatibilities.

## Test/Build Signals
Signals include successful TableGen generation for `QuantOps` and `QuantDialectBytecode`, generated docs under Dialects, and C++ compilation of files including Quant generated headers.
