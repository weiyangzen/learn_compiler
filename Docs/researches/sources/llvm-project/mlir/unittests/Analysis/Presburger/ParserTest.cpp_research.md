# Research: sources/llvm-project/mlir/unittests/Analysis/Presburger/ParserTest.cpp

## Purpose
This file tests conversion from textual MLIR affine integer-set syntax into `IntegerPolyhedron`. It checks constant folding, dimensions, symbols, inequalities, equalities, floor divisions, ceiling divisions, modulo expressions, and nested division/modulo forms.

## Important APIs/Data Structures
The local helper `makeFACFromConstraints` constructs expected `IntegerPolyhedron` instances from inequality rows, equality rows, and local floor-division descriptors. `parseAndCompare` invokes `parseIntegerPolyhedron` and compares semantic equality through `PresburgerSet::isEqual`.

## Control Flow
The main gtest case enumerates parser examples. For each string, it builds an expected polyhedron, parses the string, wraps both in `PresburgerSet`, and asserts semantic equality. Division and modulo tests add locals before adding constraints so expected coefficient columns match the parser output.

## Dependencies
The file depends on `Parser.h`, `IntegerPolyhedron`, `PresburgerSet`, `PresburgerSpace`, and gtest. It indirectly depends on MLIR affine parsing and `affine::FlatAffineValueConstraints` conversion.

## Integration Points
The parser tests validate the shared fixture mechanism used by the rest of the Presburger unit tests. They also cover the path from MLIR affine syntax into Presburger constraints, which is relevant to affine dialect analysis.

## Risks
The tests compare semantic equality, so they may not detect non-canonical but equivalent internal representations except where division columns are explicitly expected. Invalid-input coverage is described by comments but this file mainly emphasizes well-formed conversion examples.

## Test/Build Signals
The key signal is `ParseFACTest.ParseAndCompareTest` passing. Failures indicate parser conversion regressions, incorrect local division lowering, or changed semantics in `PresburgerSet::isEqual`.
