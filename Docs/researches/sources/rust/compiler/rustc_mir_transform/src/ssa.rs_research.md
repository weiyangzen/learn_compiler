# Research: sources/rust/compiler/rustc_mir_transform/src/ssa.rs

## Purpose
This file identifies MIR locals that are in SSA form for optimization passes. A local is treated as SSA when it is assigned exactly once, either as an argument or direct assignment/call destination, and that assignment dominates every real use. The file also computes copy-equivalence classes for SSA locals, tracks single `StorageLive` sites, and provides a small dataflow analysis for maybe-uninitialized locals.

## Important APIs and Data Structures
`SsaLocals` is the main result object. It stores per-local assignment state, assignment order, copy-class heads, direct-use counts, and immutable-borrowed SSA locals. Its public-in-module API includes `new`, `is_ssa`, `assignment_dominates`, `assignments`, `copy_classes`, `borrowed_locals`, and `meet_copy_equivalence`.

`SsaVisitor` walks MIR to populate assignments and uses. It uses `Set1<DefLocation>` so each local can be empty, one definition, or many definitions. `DefLocation` values come from MIR dataflow support and know how to test dominance.

`StorageLiveLocals` records whether each local has a single storage-live point. `MaybeUninitializedLocals` implements `rustc_mir_dataflow::Analysis` over `DenseBitSet<Local>`.

## Control Flow
`SsaLocals::new` initializes function arguments as SSA definitions, computes CFG dominators, and visits reachable blocks in reverse postorder so assignments are normally seen before dominated uses. It then visits debug info, checks whether shared-borrowed locals are `Freeze`, removes non-SSA locals from the assignment order, and calls `compute_copy_classes`.

`SsaVisitor::visit_place` distinguishes direct assignments and call returns from projected or dereferenced places. Direct assignment inserts an assignment location. Raw borrows, mutation, multiple assignments, or uses not dominated by the assignment force the local to `Many`. Shared and fake borrows are allowed provisionally and checked for `Freeze` after traversal.

`compute_copy_classes` scans SSA assignments of the form `local = copy/move rhs`, verifies type equality and RHS SSA-ness, and maps the local to the RHS class head. It refuses cases where borrowed locals or the return place would make renaming unsound.

## Dependencies
The file depends on MIR visitor APIs, `Body`, `PlaceContext`, `Rvalue`, `Operand`, `LocalKind`, and CFG traversal/dominators from `rustc_middle::mir`. It uses `DenseBitSet` and `IndexVec` for local-indexed storage, `Set1` for compact single-or-many state, `TyCtxt` and `TypingEnv` for `Freeze` checks, and `rustc_mir_dataflow::Analysis` for `MaybeUninitializedLocals`.

## Integration Points
SSA information is consumed by optimization passes such as SSA range propagation and copy propagation style transforms. Copy classes let downstream passes apply properties uniformly across copy-equivalent locals. `MaybeUninitializedLocals` and `StorageLiveLocals` provide reusable local-state analyses for passes that need storage and initialization facts.

## Risks
The analysis deliberately ignores indirect mutation except for the special shared-borrow `Freeze` case; any missed address-observation path could mark a non-SSA local as SSA. Dominance checks on unreachable blocks are avoided, so callers must understand that facts are for reachable MIR. Copy-class handling around `_0` is special and easy to break because the return place cannot be freely renamed. Type equality in copy classes is conservative because subtype-related copies are skipped.

## Test and Build Signals
Useful signals are MIR optimization tests that depend on SSA facts, debug-assertion runs that verify copy-class heads, and compiler test suites covering borrow/address-taken locals, call destinations, return-place copies, and uninitialized uses. Build failures would usually surface as MIR pass ICEs, bad optimization output, or failed debug assertions in `meet_copy_equivalence` and `compute_copy_classes`.
