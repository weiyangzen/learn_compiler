# Research: sources/llvm-project/mlir/examples/standalone/test/CAPI/standalone-capi-test.c

## Purpose
Lit-driven C smoke test for standalone dialect C API registration and custom type construction.

## Important APIs/Data Structures
`mlirContextCreate`, `mlirGetDialectHandle__standalone__`, `mlirDialectHandleRegisterDialect`, `mlirStandaloneCustomTypeGet`, `mlirStandaloneTypeIsACustomType`, `mlirTypeDump`, and `mlirContextDestroy`.

## Control Flow
The program creates an MLIR context, registers the standalone dialect, creates a custom type with string value `foo`, verifies the type predicate, dumps the type for FileCheck, and destroys the context.

## Dependencies
Depends on standalone C API, MLIR core C API, arith C API include availability, and `stdio`.

## Integration Points
Built by `test/CAPI/CMakeLists.txt` and run by lit through the standalone test suite.

## Risks
The test assumes registration is sufficient for constructing the type and that dump output is stable.

## Test/Build Signals
Expected output includes `!standalone.custom<"foo">` and the process returns zero.
