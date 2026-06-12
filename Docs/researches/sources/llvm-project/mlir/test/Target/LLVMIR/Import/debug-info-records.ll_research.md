# Research: sources/llvm-project/mlir/test/Target/LLVMIR/Import/debug-info-records.ll

## Purpose
This test validates import of LLVM debug variable records, including both debug-record and intrinsic-converted forms.

## Important APIs/Data Structures
It uses `#dbg_*` debug records, local variable metadata, lexical blocks, lexical block files, compile units, module flags, and functions with and without debug scopes. Expected MLIR includes `#llvm.di_local_variable` attributes and debug locations on imported operations.

## Control Flow
The functions are simple carriers for debug records. The two RUN lines import with and without `-convert-debug-rec-to-intrinsics`, both with expensive warnings enabled, so the importer must handle equivalent debug information paths.

## Dependencies
It depends on `mlir-translate -import-llvm`, `-mlir-print-debuginfo`, expensive warning emission, debug-record conversion support, split-input handling, and FileCheck.

## Integration Points
The test bridges newer LLVM debug record representation with MLIR LLVM dialect debug metadata. It ensures frontend debug info remains usable regardless of whether records are converted to intrinsics first.

## Risks
Record/intrinsic divergence can create inconsistent variable scopes or dropped debug values. Empty named info and functions without debug info are edge cases for importer diagnostics and location fallback.

## Test/Build Signals
Both RUN lines must match the same FileCheck expectations. Passing output indicates local variables and function debug scopes survive both import paths.
