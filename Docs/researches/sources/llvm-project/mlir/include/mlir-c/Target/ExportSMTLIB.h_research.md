# Research: sources/llvm-project/mlir/include/mlir-c/Target/ExportSMTLIB.h

## Purpose
This header declares C APIs for translating MLIR modules or operations to SMT-LIB text.

## Important APIs/Data Structures
- `mlirTranslateModuleToSMTLIB` emits SMT-LIB from an `MlirModule`.
- `mlirTranslateOperationToSMTLIB` emits SMT-LIB from an `MlirOperation`.
- Both functions stream output through `MlirStringCallback` and return `MlirLogicalResult`.
- Formatting/encoding options include single-use value inlining, let-body indentation, and reset emission.

## Control Flow
Clients pass the target module or operation, output callback, user data, and option booleans. The translator streams SMT-LIB chunks and returns success or failure.

## Dependencies
It includes `mlir-c/IR.h`, which also provides the callback and logical-result types through support headers.

## Integration Points
This is the C target bridge for verification or solver workflows that consume SMT-LIB generated from MLIR IR.

## Risks
Translation succeeds only for IR supported by the SMT-LIB exporter. Output callback handling must tolerate chunked emission. Option combinations may affect downstream solver readability and reset behavior.

## Test/Build Signals
Tests should translate representative supported modules/ops, exercise all boolean options, confirm failure on unsupported IR, and verify callback output assembly.
