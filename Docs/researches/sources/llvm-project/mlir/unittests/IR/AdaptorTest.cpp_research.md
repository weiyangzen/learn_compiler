# Research: sources/llvm-project/mlir/unittests/IR/AdaptorTest.cpp

## Purpose
This file tests generated operation adaptor accessors for normal, variadic, optional, and variadic-of-variadic operands in the MLIR test dialect.

## Important APIs/Data Structures
The tests use generated `FoldAdaptor` and `GenericAdaptor<ArrayRef<T>>` types for `MixedNormalVariadicOperandOp`, `OIListSimple`, and `FormatVariadicOfVariadicOperand`. Segment-size properties such as `operandSegmentSizes` and `operand_segments` drive operand slicing.

## Control Flow
The test loads the test dialect, constructs adaptor inputs as vectors, sets generated properties, and asserts that each accessor returns the expected scalar, optional, or nested range.

## Dependencies
Dependencies include generated test dialect headers and gtest/gmock. A `Builder` creates a `DenseI32ArrayAttr` for variadic-of-variadic segment sizes.

## Integration Points
This validates the contract between ODS-generated adaptor code, operation properties, and user-facing operand accessor APIs.

## Risks
Because this depends on generated test dialect artifacts, failures may come from ODS generation changes rather than handwritten code in this file.

## Test/Build Signals
Passing tests signal that generated adaptors correctly slice mixed operand groups, represent missing optional operands, compare properties, and expose variadic-of-variadic groups.
