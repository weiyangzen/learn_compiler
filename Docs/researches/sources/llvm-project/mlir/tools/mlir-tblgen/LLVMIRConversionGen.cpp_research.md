# Research: sources/llvm-project/mlir/tools/mlir-tblgen/LLVMIRConversionGen.cpp

## Purpose
`LLVMIRConversionGen.cpp` generates conversion code between MLIR LLVM dialect operations/enums and LLVM IR instructions, intrinsics, and enum APIs.

## Important APIs/Data Structures
The file registers `gen-llvmir-conversions`, `gen-op-from-llvmir-conversions`, `gen-intr-from-llvmir-conversions`, `gen-enum-to-llvmir-conversions`, `gen-enum-from-llvmir-conversions`, and `gen-convertible-llvmir-intrinsics`. Important helpers include `findNextVariable`, operand/result/attribute name classifiers, `emitOneBuilder`, `emitOneMLIRBuilder`, and enum wrappers `LLVMEnumCase`, `LLVMEnumInfo`, and `LLVMCEnumInfo`.

## Control Flow
MLIR-to-LLVM conversion reads each `LLVM_OpBase` record's `llvmBuilder`, substitutes `$` variables with module-translation lookups, attributes, result mappings, or special values, and emits a `dyn_cast` guarded builder block. LLVM-to-MLIR conversion reads `mlirBuilder`, validates/uses `llvmArgIndices`, emits operand conversion code, substitutes variables with converted operands or special importer helpers, and guards by LLVM opcode or intrinsic ID. Enum conversion generation emits switch-based to/from helpers for C++ enum classes and C-style enum values. Intrinsic-list generation emits LLVM intrinsic IDs for convertible intrinsic ops.

## Dependencies
The file depends on MLIR TableGen argument, attribute, enum, gen, and operator wrappers, LLVM sequence/string/twine/format/raw stream utilities, and TableGen diagnostics/records/backend.

## Integration Points
Generated snippets are included by LLVM dialect import/export code. They integrate with `ModuleTranslation`, `ModuleImport`, LLVM `Instruction`, `Intrinsic`, and MLIR LLVM dialect op classes. TableGen fields such as `llvmBuilder`, `mlirBuilder`, `llvmArgIndices`, `llvmInstName`, `llvmEnumName`, `llvmClassName`, `llvmEnumerant`, and `unsupported` drive output.

## Risks
Pattern substitution is strict: unknown `$` variables produce generator errors. `llvmArgIndices` must match the MLIR argument count and contain non-negative indices. Variadic operands require different lookup/conversion paths. Enum conversion assumes all handled LLVM enumerants are represented or explicitly listed as unsupported. Generated code depends on naming conventions from `tblgen::Operator::getGetterName`.

## Test/Build Signals
Build coverage comes from compiling `mlir-tblgen`. Functional signals are generator tests for LLVM dialect conversions, import/export compilation tests, and runtime round-trip tests converting MLIR LLVM dialect ops to LLVM IR and importing LLVM IR instructions/intrinsics back to MLIR.
