# Research: sources/rust/compiler/rustc_passes/src/hir_id_validator.rs

## Purpose
This file validates HIR owner and local ID invariants. It checks that HIR IDs belong to the owner currently being walked, that nested item parentage is consistent, and that each owner's `ItemLocalId`s are densely assigned.

## Important APIs/data structures
`check_crate` is the entry point. `HirIdValidator` stores `TyCtxt`, the current owner, a `GrowableBitSet<ItemLocalId>` of IDs seen for that owner, and a shared locked vector of error strings. The visitor uses `nested_filter::OnlyBodies` so bodies are included when relevant.

## Control flow
`check_crate` parallel-walks modules using `tcx.par_hir_for_each_module`. Each module gets a fresh validator that visits item-like nodes. For each item, trait item, impl item, or foreign item, the validator creates an inner visitor and calls `check`, setting the owner and walking the node. `visit_id` verifies that every visited `HirId` has the expected owner and records its local ID. After walking, `check` verifies density by comparing the maximum local ID with the number of seen IDs, then records missing and seen IDs if the sequence is sparse. Nested item references are checked against `local_parent`.

## Dependencies
The file depends on HIR intravisiting, `TyCtxt` HIR lookup and formatting helpers, parallel module traversal, `Lock`, and `GrowableBitSet`.

## Integration points
This validator is a compiler-internal consistency check rather than a normal query provider. It integrates with HIR construction/lowering validation and reports delayed bugs through the diagnostic context if invariants are violated.

## Risks
Because modules are checked in parallel, shared error collection must remain synchronized. The crate owner is exempt from density checking, so crate-level invariants differ from item-owner invariants. Any new HIR node kind that creates IDs or nested definitions must be walked correctly or this validator may miss or falsely report issues.

## Test/build signals
The main signal is absence of delayed bugs during compiler test suites. HIR-lowering tests that introduce new owners, nested definitions, body nodes, or local IDs should exercise this validator. Failures usually indicate an internal compiler bug rather than a user-facing diagnostic.
