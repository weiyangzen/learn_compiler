# Research: sources/llvm-project/mlir/lib/Dialect/Transform/Utils/Utils.cpp

## Purpose
Provides Transform dialect parsing and printing helpers for operands that can be represented either as a packed value or as a mixed static/dynamic index list.

## Important APIs/data structures
`printPackedOrDynamicIndexList` prints either `*(%packed : type)` form or delegates to `printDynamicIndexList`. `parsePackedOrDynamicIndexList` parses the star-parenthesized packed form or delegates to `parseDynamicIndexList`. It fills optional packed operands, packed type, dynamic values, optional value types, and `DenseI64ArrayAttr` static integers.

## Control Flow
Printing checks for a packed value first and asserts that unpacked values/integers are absent. Parsing looks for an optional star; if present, it parses parentheses, operand, optional type, and initializes integers to an empty dense array. Without a star, parsing falls through to the standard dynamic index list parser.

## Dependencies
Depends on MLIR op definition support and `ViewLikeInterface` utilities for dynamic index list parsing/printing.

## Integration Points
Used by transform ops with assembly formats that accept compact packed index operands as an alternative to explicit mixed static/dynamic lists.

## Risks
The packed path assumes mutually exclusive representation. Incorrect callers that provide both packed and unpacked forms will hit assertions in debug builds.

## Test/build signals
Assembly round-trip tests should cover packed value with and without type, plain dynamic/static lists, and malformed packed syntax. Build signal is the `MLIRTransformDialectUtils` target.
