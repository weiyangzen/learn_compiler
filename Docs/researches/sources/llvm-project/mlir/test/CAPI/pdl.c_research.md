# Research: sources/llvm-project/mlir/test/CAPI/pdl.c

Purpose
This C API regression test validates construction, parsing, kind predicates, equality, and printing for MLIR PDL dialect types.

Important APIs/data structures
It uses `MlirContext`, `MlirType`, `mlirTypeParseGet`, `mlirPDLAttributeTypeGet`, `mlirPDLOperationTypeGet`, `mlirPDLRangeTypeGet`, `mlirPDLTypeTypeGet`, and `mlirPDLValueTypeGet`. Predicate APIs such as `mlirTypeIsAPDLType` and subtype predicates define the observable type hierarchy.

Control flow
`main` creates a context, registers the PDL dialect, then runs one focused test for each PDL type. Each test parses textual assembly, constructs the same type through the C API, checks nullness, prints predicate results, compares equality, and dumps the type.

Dependencies
The file depends on `mlir-c/Dialect/PDL.h`, builtin type and IR C APIs, and the `mlir-capi-pdl-test` executable.

Integration points
It integrates with MLIR lit through a `RUN:` line piped to `FileCheck`, and with the C API test target listed in the MLIR test CMake dependencies.

Risks
The checks are sensitive to textual printer spelling and to the exact PDL type hierarchy exposed through C predicates. The repeated assertion messages are generic and can obscure which subtype failed.

Test/build signals
Expected output is embedded as `CHECK` comments. Success means the executable exits normally and `FileCheck` sees the parsed and constructed forms as equal.
