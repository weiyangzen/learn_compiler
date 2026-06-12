# Research: sources/llvm-project/mlir/unittests/Analysis/Presburger/PresburgerSpaceTest.cpp

## Purpose
This file tests `PresburgerSpace`, the variable-space metadata object that tracks domain, range, set dimensions, symbols, locals, and optional identifiers. It verifies insertion, removal, identifier preservation, identifier equality, variable-kind conversion, local conversion metadata loss, and symbol merge/alignment.

## Important APIs/Data Structures
The tests use `PresburgerSpace::getRelationSpace`, `PresburgerSpace::getSetSpace`, `insertVar`, `removeVarRange`, `setId`, `getId`, `Identifier`, `convertVarKind`, `getNum*Vars`, `getNumVarKind`, and `mergeAndAlignSymbols`. Stack integer addresses serve as stable identifier payloads inside individual tests.

## Control Flow
Tests construct spaces with known counts, apply one mutation, and assert updated counts and identifier positions. Conversion tests move ranges into symbols or locals and check metadata behavior. The merge test creates two relation spaces with overlapping symbol identifiers, calls `mergeAndAlignSymbols`, and verifies both spaces receive a common symbol ordering while domain/range identifiers remain untouched.

## Dependencies
The file depends on `mlir/Analysis/Presburger/PresburgerSpace.h`, gtest, and gmock. It has no parser dependency and directly exercises the space bookkeeping API.

## Integration Points
`PresburgerSpace` is used by integer polyhedra, integer relations, Presburger sets, and piecewise affine functions to interpret constraint columns. Correctness here is required before matrix constraints can be meaningfully combined.

## Risks
The identifier tests depend on pointer identity and intentional loss of identifiers when converting through locals. Off-by-one errors in insertion/removal can leave counts correct but identifiers shifted, which this file is designed to catch. Set spaces internally map set dimensions to range-like storage, which can surprise new callers.

## Test/Build Signals
Passing `PresburgerSpaceTest.*` confirms variable-space bookkeeping remains stable. Key signals are `insertVarIdentifier`, `removeVarRangeIdentifier`, `convertVarKind`, `convertVarKindLocals`, `convertVarKind2`, and `mergeAndAlignSymbols`.
