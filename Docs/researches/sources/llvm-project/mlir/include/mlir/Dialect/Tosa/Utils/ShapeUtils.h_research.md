# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tosa/Utils/ShapeUtils.h

## Purpose
Declares `ValueKnowledge`, a conservative shape/type fact structure used by TOSA shape propagation and shape-aware op construction.

## Important APIs/Data Structures
`ValueKnowledge` tracks four fields: `hasError`, `hasRank`, `sizes`, and `dtype`. Static constructors include `getKnowledgeFromType` and `getPessimisticValueState`. It can produce `ShapedTypeComponents` and MLIR tensor types, compare equality, and combine facts through `join` and `meet`.

`join` computes knowledge that is true in both inputs while preserving more precise rank and dimension information where compatible. `meet` computes a broader cover for two cases, dropping rank or dimensions when they differ.

## Control Flow
Construction from a type inspects `ShapedType`, records rank and dimensions if known, and stores element type. `join` rejects error states or dtype mismatches, handles ranked/unranked combinations, checks rank equality, and merges dimensions with dynamic dimensions treated as unknown. `meet` keeps only common dtype, common rank, and exactly equal dimensions.

## Dependencies
Depends on MLIR built-in types, generic types, `InferTypeOpInterface`, and LLVM `Sequence`/`SmallVector`.

## Integration Points
`ConversionUtils.h` uses `ValueKnowledge` when creating TOSA ops and refining inferred result types. Shape inference passes can use the same lattice-style logic to combine existing type knowledge with inferred information without overclaiming.

## Risks
The correctness invariant is that `ValueKnowledge` must never claim false facts. Bugs in `join` can create invalid static shapes; bugs in `meet` can retain too much precision across divergent paths. `getType` assumes a meaningful `dtype`, so callers should only request a type after they have concrete shaped value knowledge.

## Test/Build Signals
Compile signals are straightforward header inclusion. Tests should cover joins and meets for unranked, ranked, dynamic dimensions, mismatched ranks, mismatched dtypes, and conflicting static dimensions, plus integration through TOSA op creation and shape inference.
