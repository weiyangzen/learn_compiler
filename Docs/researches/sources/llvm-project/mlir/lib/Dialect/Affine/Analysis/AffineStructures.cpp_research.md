# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Analysis/AffineStructures.cpp

## Purpose
Implements value-aware affine constraint and relation utilities used by affine/polyhedral analysis.

## Important APIs/data structures
Main APIs include `FlatAffineValueConstraints::addInductionVarOrTerminalSymbol`, `addAffineForOpDomain`, `addAffineParallelOpDomain`, `addDomainFromSliceMaps`, `addAffineIfOpDomain`, `addBound`, `addSliceBounds`, `composeMap`, `convertLoopIVSymbolsToDims`, `getIneqAsAffineValueMap`, `FlatAffineRelation` domain/range/compose/inverse/variable methods, and `getRelationFromMap`.

## Control Flow
The constraints builder adds loop IVs as dimensions, valid terminal symbols as symbols, constants as equality bounds, and recursively adds domains for enclosing affine loops. Bound addition composes and canonicalizes maps before aligning operands into the constraint system. Relation composition aligns domain/range variables, merges symbols and locals, converts matched variables to locals, appends constraints, and removes redundant locals.

## Dependencies
Depends on Presburger integer relations/utilities, affine ops and value maps, static value utilities, integer sets, LLVM small vectors, and debug streams.

## Integration Points
Used by `AffineAnalysis.cpp` and other affine utilities to represent loop domains, slice bounds, affine maps as relations, and dependence constraints with SSA value identifiers.

## Risks
Several paths return failure for unsupported non-terminal symbols, uncomposed affine.apply operands, semi-affine cases, or expressions without explicit local representations. Domain/range variable accounting is subtle; mistakes can corrupt relation composition or inverse operations. Constant and stride handling must preserve inclusive/exclusive bound conventions.

## Test/build signals
Tests should cover loop domains with non-unit steps, affine.parallel domains, affine.if integer sets, slice bounds, map-to-relation conversion, relation composition/inversion, symbol-to-dim conversion, and inequality-to-affine-map reconstruction.
