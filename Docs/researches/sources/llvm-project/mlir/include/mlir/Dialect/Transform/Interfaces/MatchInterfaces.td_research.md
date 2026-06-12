# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/Interfaces/MatchInterfaces.td

## Purpose
Declares the Transform dialect matching op interface and native matcher traits in TableGen.

## Important APIs/data structures
Defines `MatchOpInterface`, which extends `TransformOpInterface`, and native traits `AtMostOneOpMatcher`, `SingleOpMatcher`, and `SingleValueMatcher`. The traits add required extra declarations for `matchOperation` or `matchValue`.

## Control flow
The TableGen file does not execute logic itself. It delegates runtime behavior to the C++ trait implementations in `MatchInterfaces.h`, where matching is dispatched after cardinality checks.

## Dependencies
Includes `OpBase.td` and `TransformInterfaces.td`, so matcher ops share the transform interpreter contract and failure model.

## Integration points
Transform operations attach these traits to get generated declarations and common matcher semantics. Generated interface code is emitted by the interfaces CMake target.

## Risks
Trait declarations must match the signatures expected by the C++ implementations. A matcher op that omits `getOperandHandle()` or the declared match method will fail compilation through static assertions.

## Test/build signals
Build signals are generated match interface headers and successful compilation of ops using the traits. Runtime tests should cover silenceable versus definite matcher failures.
