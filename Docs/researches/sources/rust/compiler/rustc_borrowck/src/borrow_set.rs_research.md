# Research: sources/rust/compiler/rustc_borrowck/src/borrow_set.rs

## Purpose
This file builds and stores the set of borrows discovered in a MIR body. It maps MIR locations to borrow data, tracks two-phase borrow activations, and records local-to-borrow relationships for borrow checking and external consumers.

## Important APIs/Data Structures
- `BorrowSet<'tcx>` contains `location_map`, `activation_map`, `local_map`, and `locals_state_at_exit`.
- `BorrowData<'tcx>` records reserve location, activation location, borrow kind, region, borrowed place, and assigned place.
- `TwoPhaseActivation` distinguishes non-two-phase, not-yet-activated, and activated-at-location states.
- `LocalsStateAtExit` records whether all locals or only storage-dead/moved locals are invalidated at function exit.
- `GatherBorrows` is the MIR visitor that populates the set.

## Control Flow
`BorrowSet::build` initializes `GatherBorrows`, computes local exit invalidation state, and visits basic blocks in preorder. `visit_assign` recognizes `Rvalue::Ref`, ignores places that should not be borrowed, inserts normal or two-phase borrow data, tracks pending activations by temporary local, and handles `Rvalue::Reborrow`/shared coercions. `visit_local` sees uses of pending two-phase temporaries and records activation locations. `visit_rvalue` asserts previously registered borrow data matches the MIR rvalue.

## Dependencies
The file depends on MIR visitor APIs, MIR places/rvalues/locations, move data, region variables, HIR mutability, indexed maps/sets, dense bitsets, and `PlaceExt::ignore_borrow`.

## Integration Points
Borrow checking dataflow indexes borrows through `BorrowIndex`. Consumer APIs re-export `BorrowSet`, `BorrowData`, and `TwoPhaseActivation`. Region and move analyses provide the body, move data, and local invalidation semantics used while building the set.

## Risks
Two-phase borrow handling assumes reservation assigns into a local and activation is a unique later use; violations become assertions or span bugs. Reborrow logic assumes type checking already guaranteed expected ADT/lifetime shapes. Ignoring borrow places depends on `PlaceExt` correctness and can affect soundness if too broad.

## Test/Build Signals
Borrow checker UI tests involving two-phase borrows, reborrows, shared coercions, moved locals, storage-dead locals, and ignored places are key. Debug assertions and span bugs may surface in compiler tests for malformed MIR or new MIR forms.
