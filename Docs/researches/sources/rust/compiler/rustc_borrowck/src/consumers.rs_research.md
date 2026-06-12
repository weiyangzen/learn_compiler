# Research: sources/rust/compiler/rustc_borrowck/src/consumers.rs

## Purpose
This file exposes borrow checker facts for compiler consumers outside the normal compilation path. It packages MIR bodies, borrow sets, region inference context, and optional Polonius facts.

## Important APIs/Data Structures
- Re-exports include `BorrowData`, `BorrowSet`, `TwoPhaseActivation`, `OutlivesConstraint`, `BorrowIndex`, `Borrows`, `PlaceExt`, `places_conflict`, Polonius fact types, and `RegionInferenceContext`.
- `BorrowckConsumer<'tcx>` stores requested options and collected `BodyWithBorrowckFacts` by `LocalDefId`.
- `ConsumerOptions` selects region inference only, Polonius input facts, or Polonius output facts.
- `BodyWithBorrowckFacts<'tcx>` contains the MIR body, promoted bodies, borrow set, region inference context, and optional Polonius tables/facts/output.
- `get_bodies_with_borrowck_facts` is the public entry point.

## Control Flow
A consumer is created with options, nested borrowck inserts each processed body into its map, and helper methods decide whether Polonius input or output facts should be computed. `get_bodies_with_borrowck_facts` constructs a `BorrowCheckRootCtxt` with a consumer, runs MIR borrow checking for the root and nested bodies, then returns the populated map.

## Dependencies
The file depends on MIR body/promoted types, `TyCtxt`, `LocalDefId`, `FxHashMap`, `IndexVec`, root borrowck context, borrow set/dataflow modules, place conflict logic, Polonius legacy facts, and region inference.

## Integration Points
This is the documented API for tools and full-dependency tests that need borrowck facts. It is intentionally separate from typical compilation because it copies bodies and regenerates region identifiers. The comments point consumers to query overriding when bodies may already be stolen.

## Risks
The API is not intended for normal compilation due to overhead. Polonius is explicitly unstable, so fact shapes and signatures may change. `insert_body` bugs on duplicate bodies, assuming each local definition is processed once per consumer run.

## Test/Build Signals
The referenced `tests/ui-fulldeps/obtain-borrowck.rs` style tests are key. Additional signals include successful collection of Polonius input/output facts and correctness of `calculate_borrows_out_of_scope_at_location` when used with returned region contexts.
