# Research: sources/llvm-project/mlir/unittests/Analysis/Presburger/Parser.h

## Purpose
This header provides inline parsing helpers for Presburger unit tests. It converts MLIR textual affine integer sets and affine maps into `IntegerPolyhedron`, `PresburgerSet`, `MultiAffineFunction`, `PWMAFunction`, `IntegerRelation`, and `PresburgerRelation` fixtures.

## Important APIs/Data Structures
Important helpers are `parseIntegerPolyhedron`, `parsePresburgerSet`, `parseMultiAffineFunction`, `parsePWMAF`, `parseRelationFromSet`, and `parsePresburgerRelationFromPresburgerSet`. The key data structures are `MLIRContext`, `IntegerSet`, `AffineMap`, `affine::FlatAffineValueConstraints`, `PresburgerSpace`, `IntMatrix`, and the Presburger set/relation/function wrappers.

## Control Flow
Each helper creates a local non-threaded `MLIRContext`, parses MLIR affine syntax, and converts the parsed object into Presburger structures. Set and relation helpers seed the result from the first piece, then union later pieces. Relation helpers reinterpret leading set dimensions as domain variables with `convertVarKind`.

## Dependencies
The header depends on Presburger relation/function headers, MLIR assembly parser APIs, affine analysis conversion utilities, affine expressions/maps, and integer sets. Because it is header-only, every test including it receives these parser dependencies.

## Integration Points
This file is the bridge between human-readable MLIR affine syntax and Presburger test fixtures. It is used heavily by Presburger set, relation, polyhedron, parser, simplex, and PWMA function tests.

## Risks
The helpers call `assert` or `llvm_unreachable` for invalid use, so they are intended for well-formed tests rather than robust negative parsing. Creating a new `MLIRContext` per call is simple but can hide context-sensitive parser behavior. Relation conversion assumes the caller provides the correct domain dimension count.

## Test/Build Signals
Successful compilation of tests that include this header and passing parser-backed Presburger tests are the main signals. Failures usually appear as parse failures, unreachable semi-affine map conversion, or mismatched variable-space layout in downstream assertions.
