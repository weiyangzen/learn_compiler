# Research: sources/llvm-project/mlir/include/mlir/Analysis/Presburger/PresburgerSpace.h

## Purpose
`PresburgerSpace.h` defines how variables are counted, ordered, classified, and optionally identified in MLIR's Presburger library. It is the shared space model used by relations, sets, affine functions, and constraints.

## Important APIs/Data Structures
`VarKind` classifies variables as `Symbol`, `Local`, `Domain`, `Range`, and `SetDim` as an alias for `Range`. Variables are ordered as domain, range, symbols, then locals.

`Identifier` stores a pointer-like attachment for a non-local variable, such as an MLIR `Value` or `Operation`. It supports typed construction, typed retrieval, null checks, equality, printing, and debug type checking.

`PresburgerSpace` stores counts for domain, range, symbol, and local variables. It provides relation and set factory methods, domain/range/without-local projections, count and offset queries, kind lookup, variable insertion/removal/conversion/swapping, dimension-symbol repartitioning, compatibility/equality checks, identifier enable/reset/disable/get/set, alignment checks, symbol merging/alignment, and printing.

## Control Flow
Space mutation updates kind counts and, when identifiers are enabled, keeps identifier storage aligned with non-local variables. Compatibility ignores locals, while equality includes them. Identifier alignment compares non-local identifiers where available. Symbol merging uses identifiers to reorder or add symbols so two spaces agree on symbolic variables.

## Dependencies
The header depends on LLVM `ArrayRef`, `SmallVector`, pointer-like type traits, type names, and raw streams. It does not depend directly on MLIR IR classes, allowing identifiers to be generic pointer-like payloads.

## Integration Points
Every Presburger relation, set, constraint system, and affine function uses `PresburgerSpace` to interpret coefficient columns. `FlatLinearValueConstraints` uses `Identifier` to attach MLIR SSA values to variables. Symbol alignment is critical before combining relations from different sources.

## Risks
Local variables cannot have identifiers, and APIs assert if asked for local IDs. Null identifiers are considered unequal even to other null identifiers, affecting merge/alignment behavior. The `SetDim` alias means set-style dimension code must understand that dimensions are stored as range variables internally. Typed identifier retrieval depends on matching pointer-like type; debug builds assert on mismatch. Incorrect space mutation without matching matrix updates in callers can corrupt relation interpretation.

## Test/Build Signals
Tests should cover offsets and kind lookup for relation and set spaces, variable insertion/removal/conversion/swap, dimension-symbol repartitioning, compatibility vs equality, identifier reset/disable, null identifier equality, typed retrieval, alignment checks, and symbol merge ordering. Build signals include changes in LLVM pointer-like traits or type-name behavior.
