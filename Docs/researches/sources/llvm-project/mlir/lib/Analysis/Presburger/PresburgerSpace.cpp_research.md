# Research: sources/llvm-project/mlir/lib/Analysis/Presburger/PresburgerSpace.cpp

## Purpose

`PresburgerSpace.cpp` implements variable-space bookkeeping for Presburger sets and relations. It tracks counts and ordering of domain, range, symbol, and local variables, optionally associates non-local variables with `Identifier`s, and provides utilities for converting between relation and set views.

This file is foundational: every Presburger constraint matrix relies on the offsets and counts defined here to interpret coefficient columns correctly.

## Important APIs/data structures

- `Identifier` wraps an opaque `value` plus an ABI-check-only type tag and supports equality, printing, and dumping.
- `PresburgerSpace` stores counts for `numDomain`, `numRange`, `numSymbols`, and `numLocals`, plus optional `identifiers` for non-local variables.
- `getDomainSpace()`, `getRangeSpace()`, and `getSpaceWithoutLocals()` derive related spaces.
- `getNumVarKind()`, `getVarKindOffset()`, `getVarKindEnd()`, `getVarKindOverlap()`, and `getVarKindAt()` define column layout.
- `insertVar()`, `removeVarRange()`, `convertVarKind()`, and `swapVar()` mutate variable layout and identifiers.
- `isCompatible()`, `isEqual()`, and `isAligned()` distinguish count compatibility from identifier alignment.
- `setVarSymbolSeparation()` and `mergeAndAlignSymbols()` adjust dim/symbol partitioning and align symbol identifiers across spaces.

## Control Flow

Space derivation methods copy the current space and then remove or convert variable kinds. Domain extraction removes range variables and converts domain variables into set dimensions. Range extraction removes domain variables. Removing locals strips local variables while preserving domain/range/symbol shape.

Kind queries use the fixed ordering `Domain`, `Range`, `Symbol`, `Local`. Offsets are computed from preceding kind counts, and `getVarKindAt()` maps an absolute position back to a kind.

Variable insertion and removal adjust the relevant count and, when identifiers are enabled, insert or erase identifier entries for non-local variables. Locals intentionally have no identifiers.

`convertVarKind()` moves variables between kind buckets by updating identifiers first, handling insertion-before-source offset shifts, then adjusting source and destination counts. `swapVar()` swaps identifiers for non-local variables and clears the identifier if one side is local.

Alignment checks require both spaces to either use identifiers or not. Identifier-aware alignment compares ids by kind; non-identifier alignment falls back to counts. `mergeAndAlignSymbols()` first orders or inserts this space's symbols into `other`, then inserts any remaining symbols from `other` into this space.

## Dependencies

- `PresburgerSpace.h` declares the data model, `VarKind`, constructors, and inline helpers used here.
- `llvm/Support/ErrorHandling.h` provides `llvm_unreachable`.
- `llvm/Support/raw_ostream.h` provides printing.
- Standard algorithms and assertions are used for identifier movement and validation.

## Integration Points

- `IntegerRelation`, `PresburgerRelation`, `PWMAFunction`, `Simplex`, and utility routines all rely on this layout for matrix column interpretation.
- Identifier alignment supports symbol merging across Presburger objects that carry MLIR value-like identities.
- Relation operations use `getDomainSpace()`, `getRangeSpace()`, and `getSpaceWithoutLocals()` when projecting or wrapping disjuncts.

## Risks

- Offset correctness is critical. Any count update that fails to maintain the fixed kind order can corrupt every coefficient interpretation downstream.
- `Identifier::isEqual()` returns false for null identifiers, so unset ids never align semantically.
- `convertVarKind()` only changes space metadata and identifiers; callers that own constraint matrices must also move or reinterpret corresponding columns correctly.
- Locals do not carry identifiers, so converting to/from locals loses or creates empty id slots.
- `getVarKindOverlap()` returns zero only when `overlapStart > overlapEnd`; adjacent ranges produce zero because subtraction also returns zero, but future edits should preserve half-open range semantics.

## Test/build signals

- Unit tests should verify offsets, ends, and kind lookups after insert/remove/convert operations across all variable kinds.
- Identifier tests should cover null ids, alignment mismatch when only one space uses ids, symbol merging order, and local-variable id clearing.
- Presburger relation and affine analysis tests indirectly exercise this file through every constraint operation.
- Assertion-enabled builds catch invalid positions, invalid conversion ranges, and ABI-breaking identifier type mismatches.
