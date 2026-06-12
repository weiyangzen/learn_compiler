# Research: sources/llvm-project/mlir/test/python/dialects/linalg/opdsl/test_core_named_ops.py

## Purpose
This small test verifies that the core linalg named-op library can be dumped through the OpDSL tooling and contains representative generated entries.

## Important APIs/data structures
The test invokes `mlir.dialects.linalg.opdsl.dump_oplib` on `.ops.core_named_ops`. It does not define Python functions itself; the important data is the serialized op library containing entries such as `copy`, `NegFOp`, and `PowFOp`.

## Control flow
There is no Python runtime logic beyond lit invoking the module. FileCheck checks that at least one known op name is present and that special scalar-function name mappings for `negf` and `powf` produce the expected C++ class names.

## Dependencies
Dependencies are the installed linalg OpDSL package and the core named ops module importable as `.ops.core_named_ops`.

## Integration points
It is a broad smoke test for the packaged named-op definitions and their serialization path. It specifically protects special cases in generated class naming.

## Risks
Because it checks only a few strings, it will not catch most core named-op metadata regressions. However, it is sensitive to module import path changes and class-name spelling changes.

## Test/build signals
The lit command is `%PYTHON -m mlir.dialects.linalg.opdsl.dump_oplib .ops.core_named_ops | FileCheck %s`. Passing output includes `name: copy`, `cpp_class_name: NegFOp`, and `cpp_class_name: PowFOp`.
