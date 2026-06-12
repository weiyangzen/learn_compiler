# Research: sources/llvm-project/mlir/lib/Pass/IRPrinting.cpp

## Purpose
This file implements pass-manager IR printing instrumentation, supporting before/after dumps to a stream or a structured file tree.

## Important APIs/data structures
Key classes are `IRPrinterInstrumentation`, `PassManager::IRPrinterConfig`, `BasicIRPrinterConfig`, and `FileTreeIRPrinterConfig`. Important helpers are `printIR`, `printIRHeader`, `getOpAndSymbolNames`, `createDirectoryOrPrintErr`, and `createTreePrinterOutputPath`. It uses `OperationFingerPrint` for print-after-on-change behavior.

## Control Flow
Instrumentation skips adaptor passes, optionally records a pre-pass fingerprint, and delegates printing decisions to the configured `IRPrinterConfig`. After a pass, it can suppress output for failure-only mode or when the fingerprint did not change. Failed passes print through `runAfterPassFailed`. Stream mode writes to one `raw_ostream`; file-tree mode creates nested directories from operation names and symbol names and writes numbered `.mlir` files.

## Dependencies
The file depends on `PassDetail.h`, symbol table utilities, `PassManager`, file utilities, LLVM filesystem/path APIs, `ToolOutputFile`, and string formatting helpers.

## Integration Points
`PassManager::enableIRPrinting` and `enableIRPrintingToFileTree` install this instrumentation. Command-line options in `PassManagerOptions.cpp` configure these APIs. Output is part of MLIR tool debugging workflows.

## Risks
Module-scope printing is rejected when multithreading is enabled because printing the top-level operation from nested passes is not thread-safe. File-tree paths sanitize only operation dots and symbol path separators; unusual names may still produce surprising but valid paths. Fingerprint bookkeeping is keyed by `Pass *`, so instrumentation ordering must preserve before/after pairing.

## Test/build signals
Useful tests cover before/after filters, failure-only printing, change-only printing, module-scope restrictions with threading, file-tree output naming, symbol names, and nested pass managers. Build requires `MLIRPass` to link file utilities and symbol table support.
