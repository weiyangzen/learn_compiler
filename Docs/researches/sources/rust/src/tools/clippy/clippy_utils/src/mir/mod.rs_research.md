# Research: sources/rust/src/tools/clippy/clippy_utils/src/mir/mod.rs

## Purpose

`mir/mod.rs` is the public entry point for Clippy's MIR utilities. It exposes possible-borrower analysis and provides focused helpers for tracking local uses after a location, detecting control-flow cycles, mapping HIR expressions to MIR locals, and finding assignment locations for a MIR local.

## Important APIs/data structures

- `LocalUsage` records `local_use_locs` and `local_consume_or_mutate_locs`.
- `visit_local_usage` visits reachable MIR after a starting `Location` for a fixed array of locals.
- Internal visitor `V` classifies matching place uses by `PlaceContext`.
- `block_in_cycle` detects whether a `BasicBlock` can reach itself.
- `used_exactly_once` wraps local-use traversal for one local and rejects looped uses.
- `enclosing_mir`, `expr_local`, and `local_assignments` bridge HIR nodes, optimized MIR bodies, and assignment sites.
- `PossibleBorrowerMap` is re-exported from `possible_borrower.rs`.

## Control flow

`visit_local_usage` builds a postorder traversal from the starting block, reverses it, and folds over blocks while giving up if a terminator directly returns to the starting block. Visitor `V::visit_place` ignores locations at or before the requested start point, then records matching locals as general uses except for drops and non-uses. Moves, inspections, and borrows are additionally recorded as consume-or-mutate locations.

`used_exactly_once` starts from the beginning of the MIR, filters out assignment locations, and succeeds only when one non-assignment use remains and that use's block is not in a cycle. `local_assignments` scans every statement index, including terminators, and `is_local_assignment` recognizes assignments, call destinations, and inline assembly outputs.

## Dependencies

The module depends on rustc MIR bodies, basic blocks, locals, locations, places, statement and terminator kinds, inline assembly operands, `PlaceContext`, MIR traversal utilities, `DenseBitSet`, `TyCtxt`, and HIR `HirId`/`Expr`. It imports local submodules `possible_borrower`, `possible_origin`, and `transitive_relation`.

## Integration points

Clippy lints use these helpers when HIR alone cannot answer dataflow questions, especially around redundant clones, single-use temporaries, and local assignment/use checks. `enclosing_mir` retrieves optimized MIR for functions and closures. `expr_local` provides an expensive span-based bridge from a HIR expression to a MIR local. The `PossibleBorrowerMap` re-export supports lints that need conservative alias and borrower information.

## Risks

The local-use analysis is approximate and gives up on simple loop-back patterns; more complex cycles are only checked by `block_in_cycle` in `used_exactly_once`. `expr_local` relies on local declaration source spans matching HIR expression spans, which can fail for lowered or macro-generated constructs. Classification by `PlaceContext` must be revisited when rustc adds contexts or changes MIR semantics. Optimized MIR may not correspond exactly to source-level HIR expectations.

## Test/build signals

Good tests include locals used once, used only by assignment, moved, inspected, mutably borrowed, used in loops, assigned by calls, assigned by inline assembly outputs, and expressions whose MIR locals can or cannot be recovered. Build failures are likely when rustc changes MIR visitor APIs, `PlaceContext`, statement/terminator variants, inline assembly operands, or optimized-MIR queries.
