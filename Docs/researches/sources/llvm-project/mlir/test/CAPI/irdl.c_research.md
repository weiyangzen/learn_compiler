# Research: sources/llvm-project/mlir/test/CAPI/irdl.c

## Purpose
This C API test validates IRDL dialect loading through the C API and creation/printing of IRDL variadicity attributes.

## Important APIs/Data Structures
The file defines two IR snippets: `irdlDialect`, declaring `foo` and `bar` dialects with operations, and `newDialectUsage`, using those dynamically loaded operations. Important APIs include `mlirGetDialectHandle__irdl__`, `mlirDialectHandleLoadDialect`, `mlirLoadIRDLDialects`, `mlirIRDLVariadicityAttrGet`, and `mlirIRDLVariadicityArrayAttrGet`.

## Control Flow
`main` creates a context, loads the IRDL dialect, parses the IRDL dialect declaration module, calls `mlirLoadIRDLDialects`, destroys the declaration module, parses a module using the newly loaded dialects, dumps it, runs `testVariadicityAttributes`, then destroys the context. The helper creates single, optional, variadic, and array variadicity attributes and dumps each.

## Dependencies
The file includes `mlir-c/Dialect/IRDL.h`, `mlir-c/IR.h`, and `mlir-c/Support.h`.

## Integration Points
It is built as `mlir-capi-irdl-test` in the CAPI CMake file. It exercises dynamic dialect registration from IRDL definitions and checks that generated C API attribute helpers print expected assembly.

## Risks
Dynamic dialect loading depends on correct IRDL module parsing and context mutation. Printer format changes for IRDL attributes or dynamically loaded ops would require FileCheck updates.

## Test/Build Signals
The RUN line pipes `mlir-capi-irdl-test` into FileCheck. Checks expect a module containing `"foo.op"` and `"bar.op"` plus `#irdl<variadicity ...>` and `#irdl<variadicity_array[...]` outputs.
