# Research: sources/llvm-project/mlir/test/CAPI/pass.c

## Purpose
This C API test validates pass manager construction, nested pass pipelines, pipeline printing/parsing, parse error capture, callback suppression, and externally defined C API passes.

## Important APIs/Data Structures
Important APIs include `MlirPassManager`, `MlirOpPassManager`, `mlirPassManagerCreate`, `mlirPassManagerGetNestedUnder`, `mlirOpPassManagerGetNestedUnder`, `mlirCreateTransformsPrintOpStatsPass`, `mlirPrintPassPipeline`, `mlirParsePassPipeline`, `mlirOpPassManagerAddPipeline`, `mlirCreateExternalPass`, and `mlirExternalPassSignalFailure`. `TestExternalPassUserData` tracks construct, destruct, initialize, clone, and run callback counts.

## Control Flow
The test parses small modules/functions, runs print-op-stats at top-level and nested managers, prints nested pipelines, verifies parsing fails before pass registration and succeeds after registration, captures invalid pipeline diagnostics through callbacks, and confirms callback suppression with `dontPrint`. `testExternalPass` creates generic, operation-specific, initialized, initialize-failing, and run-failing external passes, runs them through pass managers, and validates callback counts and failure propagation.

## Dependencies
The file includes C API headers for Pass, Func dialect, IR, RegisterEverything, and Transforms, plus standard C headers.

## Integration Points
It is built as `mlir-capi-pass-test` from the CAPI CMake file. It validates behavior relied on by out-of-tree clients that register and run passes through the C API.

## Risks
External pass lifetime is callback-driven; incorrect clone/destruct expectations can hide leaks or double frees. Pipeline text is printer-sensitive. Parallel nested pass execution can affect clone counts, so the test checks relative rather than absolute clone construction.

## Test/Build Signals
The RUN line pipes `mlir-capi-pass-test` through FileCheck. Checks cover operation statistics, printed pipelines, parse errors, suppressed callback output, and all external-pass callback count messages via explicit failure exits.
