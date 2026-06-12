# Research: sources/llvm-project/mlir/unittests/Analysis/Presburger/PWMAFunctionTest.cpp

## Purpose
This file tests Presburger piecewise multi-affine functions (`PWMAFunction`) and their union-by-lexicographic optimization behavior. It validates equality, evaluation at points, local-id cleanup regressions, and lexicographic min/max combination across simple, complex, and division-containing pieces.

## Important APIs/Data Structures
The tests use `PWMAFunction`, `MultiAffineFunction`, `PresburgerSet`, `IntegerPolyhedron`, `PresburgerSpace`, `parsePWMAF`, and gtest matchers such as `ElementsAre`. Pieces are expressed as affine integer-set domains paired with affine maps.

## Control Flow
Most tests parse one or more domain/map pairs into a `PWMAFunction`, then evaluate equality, `valueAt`, or a union operation. Lexicographic union tests build overlapping domains and ensure the selected output is the lexicographic maximum or minimum among active pieces. Regression tests remove IDs or redundant locals and assert the function remains valid.

## Dependencies
The file depends on local `Parser.h`, Presburger `PWMAFunction` APIs, and MLIR affine-map parsing through the helper. It uses gtest/gmock for pointwise and structural assertions.

## Integration Points
`PWMAFunction` is used by symbolic Presburger optimization and analysis routines that return piecewise affine answers. These tests connect parser-generated domains and maps with set operations and multi-output lexicographic selection.

## Risks
Piece ordering and overlapping domains can mask bugs if equality is only semantic over tested points. Division-backed pieces add risk around local variable representation and simplification. Lexicographic min/max behavior is sensitive to output tuple ordering.

## Test/Build Signals
Passing `PWMAFunction.*` and `PWAFunctionTest.isEqual` shows that piecewise affine functions parse, compare, evaluate, and combine correctly. The most useful regression signals are `removeIdRangeRegressionTest`, `eliminateRedundantLocalIdRegressionTest`, `unionLexMaxComplex`, `unionLexMinComplex`, and `unionLexMinWithDivs`.
