# Research: sources/rust/compiler/rustc_borrowck/src/path_utils.rs

## Purpose
This file centralizes small path-related borrowck helpers: iterating over borrows that may conflict with a place, determining whether a two-phase borrow is active at a location, identifying borrows of local data for coroutine/yield checks, and recognizing closure/coroutine upvar field projections.

## Important APIs/Data Structures
- `each_borrow_involving_path` filters `BorrowSet::local_map` by local, candidate predicate, and `places_conflict::borrow_conflicts_with_place`, then invokes a callback for matching borrows.
- `is_active` models two-phase borrow activation using `BorrowData::activation_location` and MIR dominators.
- `borrow_of_local_data` returns false for indirect reborrows, used when invalidating local borrows at yields or exits.
- `is_upvar_field_projection` recognizes `ProjectionElem::Field` from closure/coroutine/coroutine-closure self places, with special by-reference deref handling.

## Control Flow
`each_borrow_involving_path` first narrows by the accessed place’s base local to avoid scanning unrelated loans. It skips candidate indices rejected by the caller, checks precise place conflict with overlap bias, and stops early if the callback returns `ControlFlow::Break`.

`is_active` returns immediately for non-two-phase and never-activated borrows. For activated two-phase borrows, it treats points dominated by the activation as active; points between reservation successor and activation are inactive; other points are conservatively active.

## Dependencies
The helpers depend on `BorrowSet`, `BorrowData`, `TwoPhaseActivation`, `BorrowIndex`, MIR `Place`, `PlaceRef`, `Location`, dominator information, and `places_conflict`. Upvar detection depends on captured-place metadata and MIR place typing through `TyCtxt`.

## Integration Points
`lib.rs` uses these helpers in access conflict checking, two-phase activation checks, coroutine local-borrow checks, and upvar mutation propagation. Legacy Polonius invalidation generation uses the same `each_borrow_involving_path` and `is_active` logic to emit fact-level invalidations aligned with standard borrowck behavior.

## Risks
Two-phase activation depends on dominance assumptions documented in the function; incorrect MIR dominance or reservation/activation placement can make active/inactive classification wrong. `each_borrow_involving_path` uses overlap bias, so callers must choose the right conflict predicate for their soundness goal. Upvar detection assumes direct field access to closure/coroutine `self` in current MIR shape.

## Test/Build Signals
Two-phase borrow UI tests, coroutine/yield borrow tests, closure upvar mutation lint tests, and Polonius legacy invalidation tests exercise these helpers indirectly. Regressions would usually appear as changed borrow errors, missing borrow errors, or incorrect `unused_mut` propagation for captured variables.
