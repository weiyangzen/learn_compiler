# Research: sources/llvm-project/mlir/test/python/dialects/pdl_types.py

## Purpose
This test validates PDL type Python wrappers and type hierarchy behavior. It also checks that constructing a PDL type without an active MLIR context raises a controlled runtime error.

## Important APIs/data structures
The file uses `pdl.AttributeType`, `OperationType`, `RangeType`, `TypeType`, and `ValueType`. It compares parsed types from `Type.parse` with constructed types from `.get()` and inspects `RangeType.element_type`.

## Control flow
Each decorated test runs independently. The first five tests open a `Context`, parse and construct a PDL type, assert `isinstance` relationships and equality, then print types. The final test calls `pdl.ValueType.get()` outside a context and asserts the RuntimeError message contains the expected context requirement.

## Dependencies
Dependencies are core MLIR IR and `mlir.dialects.pdl`.

## Integration points
It verifies that dialect-specific type casters are registered in the Python type hierarchy and that context management errors propagate through the binding layer.

## Risks
The final error-message substring is binding-infrastructure dependent. Type hierarchy tests are sensitive to changes in wrapper subclass registration.

## Test/build signals
The lit command is `%PYTHON %s | FileCheck %s`. Passing output prints `!pdl.attribute`, `!pdl.operation`, `!pdl.range<type>`, `!pdl.type`, and `!pdl.value`, with no assertion failure.
