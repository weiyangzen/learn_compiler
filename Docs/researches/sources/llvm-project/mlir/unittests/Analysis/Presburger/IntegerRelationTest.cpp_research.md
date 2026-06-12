# Research: sources/llvm-project/mlir/unittests/Analysis/Presburger/IntegerRelationTest.cpp

## Purpose
This file tests `IntegerRelation`, the relation-oriented extension of Presburger integer constraints with domain, range, symbol, and local variables. It verifies relation inversion, domain/range extraction, composition-style application, symbolic lexicographic optimization, symbol alignment, variable-kind conversion, range products, simplification, modulo locals, and full-dimensionality checks.

## Important APIs/Data Structures
Key APIs include `IntegerRelation`, `IntegerPolyhedron`, `PresburgerSpace`, `Simplex`, `VarKind`, `Identifier`, `MaybeLocalRepr`, and helper parsing from `Parser.h`. The tests use `ElementsAre` to validate coefficient row contents and explicit identifier addresses to verify symbol merge/alignment behavior.

## Control Flow
Each test starts from parsed affine set syntax or explicit relation construction, mutates the relation, then checks either semantic equality, variable counts, coefficient storage, or optimizer results. Symbol alignment tests build two relations with overlapping and disjoint identifiers, call `mergeAndAlignSymbols`, and assert that both spaces and constraint matrices are expanded consistently. Range-product tests combine relations and inspect domain/range/symbol layouts under empty and non-empty inputs.

## Dependencies
The file depends on the Presburger relation implementation, `PresburgerSpace`, `Simplex`, local parser helpers, gtest, and gmock. It assumes the parser maps set dimensions into relation dimensions before `convertVarKind` changes domain/range classifications.

## Integration Points
`IntegerRelation` underlies `PresburgerRelation`, relation application, symbolic optimization, and MLIR affine relation reasoning. These tests are integration points between space bookkeeping and constraint matrix mutation, particularly where symbols must align before binary operations.

## Risks
Identifier-backed symbol alignment is pointer-sensitive and can regress without obvious constraint-count failures. Converting variables to locals can drop identifier metadata by design, so tests must distinguish expected metadata loss from accidental loss. Range product and simplification behavior also depends on consistent dimension ordering.

## Test/Build Signals
Passing `IntegerRelationTest.*` in the Presburger unit tests indicates that relation-space manipulations and relation-level operations still match expected semantics. High-value regression signals include `mergeAndAlignSymbols`, `convertVarKindToLocal`, `rangeProductSymbols`, `addLocalModulo`, `simplifyRegression`, and `isFullDim`.
