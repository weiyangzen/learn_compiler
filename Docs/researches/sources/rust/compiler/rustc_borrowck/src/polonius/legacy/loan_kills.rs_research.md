# Research: sources/rust/compiler/rustc_borrowck/src/polonius/legacy/loan_kills.rs

## Purpose
This file emits legacy Polonius `loan_killed_at` facts and CFG edge facts. Kills identify points where assignments, storage death, or call destinations end borrow propagation for loans tied to overwritten or dead places.

## Important APIs/Data Structures
- `emit_loan_kills` drives a `LoanKillsGenerator` over every basic block.
- `LoanKillsGenerator` records into `PoloniusFacts::loan_killed_at` and `cfg_edge`.
- `record_killed_borrows_for_place` handles whole locals, single derefs, and deeper projections.
- `record_killed_borrows_for_local` emits kills for all borrow indices in `BorrowSet::local_map`.

## Control Flow
For every statement, the visitor emits start-to-mid and mid-to-next-start CFG edges. `StorageDead(local)` kills borrows of the local. Assignments kill borrows of the assigned place before visiting the rvalue. Terminators emit start-to-mid CFG edges and mid-to-successor-start edges; call destinations also kill borrows of the destination.

Whole local and one-level deref places kill all borrows for that local. Deeper projections scan the local’s borrow indices and use `places_conflict` with `PlaceConflictBias::NoOverlap` to kill only conflicting borrows at the location midpoint.

## Dependencies
The file depends on MIR visitor APIs, `BorrowSet`, `PoloniusLocationTable`, `PoloniusFacts`, and `places_conflict`.

## Integration Points
`polonius/legacy/mod.rs::emit_facts` calls this before loan invalidations and access facts. CFG edges emitted here are part of the same legacy fact set consumed by `polonius_engine` and dumped by `-Znll-facts`.

## Risks
This module owns CFG facts as a side effect of loan kill generation, so disabling or changing kill traversal could accidentally affect graph facts. Projection kill precision depends on `places_conflict` with no-overlap bias; overly aggressive disjointness could under-kill, while too much overlap reduces precision. New terminator successor semantics must be reflected in CFG edge emission.

## Test/Build Signals
Legacy Polonius fact tests should show changes in `cfg_edge.facts` and `loan_killed_at.facts`. Assignment, `StorageDead`, and call-destination borrow tests are behavioral signals. MIR terminator API changes can break compilation.
