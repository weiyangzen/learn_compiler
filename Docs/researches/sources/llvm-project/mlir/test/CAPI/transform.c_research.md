# Research: sources/llvm-project/mlir/test/CAPI/transform.c

Purpose
This C API test covers Transform dialect type constructors and classifiers for generic and named operation handle types.

Important APIs/data structures
It uses `MlirType`, `mlirTransformAnyOpTypeGet`, `mlirTransformOperationTypeGet`, `mlirTypeIsATransformAnyOpType`, `mlirTypeIsATransformOperationType`, and `mlirTransformOperationTypeGetOperationName`.

Control flow
`main` registers the Transform dialect, then tests `!transform.any_op` and `!transform.op<"foo.bar">`. Each test parses the textual type, constructs it with the C API, compares equality, checks positive and negative classifiers, and dumps the constructed type.

Dependencies
It depends on the Transform dialect C header plus core IR/support C APIs.

Integration points
The test confirms that Transform dialect handle types are visible and stable through the C API used by external tools.

Risks
Operation name handling relies on `MlirStringRef` equality and exact printer escaping for quoted operation names.

Test/build signals
The `mlir-capi-transform-test` executable is checked with `FileCheck` for equality, classifier booleans, operation-name equality, and canonical dumps.
