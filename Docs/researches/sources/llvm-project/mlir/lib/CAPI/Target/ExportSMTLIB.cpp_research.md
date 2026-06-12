# Research: sources/llvm-project/mlir/lib/CAPI/Target/ExportSMTLIB.cpp

## Purpose
This file implements the C API for exporting MLIR operations or modules to SMT-LIB text.

## Important APIs/data structures
The exported functions are `mlirTranslateOperationToSMTLIB` and `mlirTranslateModuleToSMTLIB`. They use `MlirOperation`, `MlirModule`, `MlirStringCallback`, `MlirLogicalResult`, `mlir::detail::CallbackOstream`, and `smt::SMTEmissionOptions`.

## Control Flow
The operation-level function creates a callback-backed output stream, fills `SMTEmissionOptions` from C booleans for single-use inlining, let-body indentation, and reset emission, then calls `smt::exportSMTLIB`. The module-level function unwraps the module into its operation and delegates to the operation-level function.

## Dependencies
The file includes `mlir-c/Target/ExportSMTLIB.h`, C API IR/support/util headers, and `mlir/Target/SMTLIB/ExportSMTLIB.h`.

## Integration Points
This wrapper lets C clients emit SMT-LIB from MLIR modules after building or parsing IR through `IR.cpp`. It is packaged in the `MLIRCAPIExportSMTLIB` target and depends on the SMT export library.

## Risks
The input operation must be suitable for the SMT-LIB exporter; unsupported operations or malformed IR produce failure. Output delivery relies on the callback remaining valid for the whole export call. Option booleans directly affect generated text shape and solver interaction.

## Test/build signals
Build coverage is through `MLIRCAPIExportSMTLIB`. Tests should export a supported module, verify callback text, exercise option combinations, and check failure is returned for unsupported input.
