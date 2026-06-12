# Research: sources/rust-clippy/clippy_utils/src/mir/mod.rs

## Purpose
`mir/mod.rs` is the public entry point for Clippy's MIR utilities. It exposes borrower analysis and provides focused helpers for tracking local uses after a location, detecting control-flow cycles, mapping HIR expressions to MIR locals, and finding assignments to a MIR local.

## Important APIs/data structures
`LocalUsage` records two location lists: all uses of a local and uses that consume or mutate it. `visit_local_usage` visits reachable MIR after a given `Location` for a fixed array of locals and returns per-local usage data unless a simple loop back to the start block is found. `used_exactly_once` wraps that analysis for a single local. `block_in_cycle` detects whether a `BasicBlock` can reach itself. `enclosing_mir`, `expr_local`, and `local_assignments` connect HIR/MIR ownership and local assignment sites. The module re-exports `PossibleBorrowerMap` from `possible_borrower.rs`.

## Control flow
`visit_local_usage` performs a postorder traversal from the requested block, reverses it into forward-ish order, gives up if a block's terminator directly returns to the starting block, and runs visitor `V` on each basic block. `V::visit_place` ignores places at or before the starting location, then classifies matching locals by `PlaceContext`: most real uses enter `local_use_locs`, while moves, inspections, and borrows enter `local_consume_or_mutate_locs`. `used_exactly_once` filters out assignment locations and rejects a single use if that use is inside a cycle. `local_assignments` iterates every statement index, including terminators, and delegates to `is_local_assignment`.

## Dependencies
This module depends on rustc MIR bodies, places, locals, locations, statement and terminator kinds, place-use contexts, MIR traversal utilities, `DenseBitSet`, `TyCtxt`, and HIR `HirId`/`Expr`. It imports submodules `possible_borrower`, `possible_origin`, and `transitive_relation`.

## Integration points
Clippy lints use these helpers when HIR alone cannot answer dataflow questions, especially around redundant clones, single-use temporaries, and local assignment/use analysis. `enclosing_mir` retrieves optimized MIR for enclosing functions or closures, while `expr_local` provides an expensive span-based bridge from HIR expressions to MIR locals. The `PossibleBorrowerMap` re-export is used by lints that need conservative alias/borrower information.

## Risks
The local-use analysis is intentionally approximate and gives up on simple loop patterns; more complex cycles are handled by `block_in_cycle` only in `used_exactly_once`. `expr_local` relies on local declaration source spans matching HIR expression spans, which is not guaranteed for all lowered or macro-generated constructs. Classification by `PlaceContext` may need updates when rustc adds contexts or changes MIR semantics. Using optimized MIR can differ from source-level HIR expectations.

## Test/build signals
Useful tests include locals used once, used only by assignment, moved, borrowed mutably, used in loops, assigned by calls, assigned by inline asm outputs, and expressions whose MIR locals can or cannot be recovered. Build failures may arise from rustc MIR visitor API, `PlaceContext`, statement/terminator variants, or optimized-MIR ownership query changes.
