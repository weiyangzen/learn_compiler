# Research: sources/rust/compiler/rustc_borrowck/src/places_conflict.rs

## Purpose
This file implements the core place-overlap predicate used by borrowck to decide whether a borrow and an access conflict. It reasons structurally from the shared base local through projections and conservatively models fields, dereferences, arrays, slices, enum variants, unions, shallow accesses, drops, and conflict bias.

## Important APIs/Data Structures
- `PlaceConflictBias::{Overlap, NoOverlap}` controls conservative handling of unknowable index equality.
- `places_conflict` is a public helper for mutable-borrow/deep-access comparisons.
- `borrow_conflicts_with_place` is the main predicate parameterized by borrow kind, access depth, and bias.
- `place_components_conflict` walks borrow and access projections in lockstep.
- `place_projection_conflict` classifies one pair of projection elements as `Overlap::{Arbitrary, EqualOrDisjoint, Disjoint}`.

## Control Flow
The main predicate first rejects different base locals and fast-paths identical locals with no projections. It then zips borrow and access projections. Each matched projection pair either proves disjointness, recurs for equal-or-disjoint cases, or gives up as conflict for arbitrary overlap, notably different union fields.

If the access path runs out before the borrow path, the remaining borrow projections are checked against access depth. Shallow artificial fields such as array length/fake borrow do not conflict with real data, shallow access stops at deref, drops through mutable references do not access referents, and ADTs with destructors can make field drops conflict. If the borrow path runs out first, full borrows conflict with equal/prefix accesses, except shallow fake borrows can be non-conflicting when the access is deeper.

## Dependencies
The code depends on MIR `Place`, `PlaceRef`, `ProjectionElem`, `BorrowKind`, `FakeBorrowKind`, `MutBorrowKind`, type information from `TyCtxt`, and access classification enums from `lib.rs`.

## Integration Points
`path_utils::each_borrow_involving_path` uses this predicate for access checks. `lib.rs` also uses it for exit invalidation checks. Legacy Polonius loan kills use the same logic with `PlaceConflictBias::NoOverlap` for kill precision. The dataflow layer calls `places_conflict` for borrow-related analyses outside the main checker.

## Risks
This file is a soundness-critical precision boundary. Runtime indexing must be biased correctly by caller context. Union fields intentionally fall back to conflict. Slice/subslice arithmetic must stay aligned with MIR projection semantics. New projection variants must be handled explicitly; `UnwrapUnsafeBinder` is currently a `todo!` in `place_projection_conflict`, so MIR reaching this path would panic.

## Test/Build Signals
Borrowck UI tests for disjoint fields, enum variants, unions, array/slice indexing, shallow borrows, drop order, and two-phase borrows exercise this file. Build signals include exhaustiveness errors when MIR projection variants change and behavioral changes in Polonius kill/invalidations tests.
