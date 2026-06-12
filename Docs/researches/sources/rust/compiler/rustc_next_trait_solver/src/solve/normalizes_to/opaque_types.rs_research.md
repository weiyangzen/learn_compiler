# Research: sources/rust/compiler/rustc_next_trait_solver/src/solve/normalizes_to/opaque_types.rs

## Purpose

This file computes `NormalizesTo` goals for opaque types. Opaque normalization depends strongly on the current `TypingMode`: coherence treats opaques as ambiguous but checks hidden-type bounds, defining scopes register or reuse hidden types, post-analysis modes use known hidden types, and erased mode treats opaques as rigid while recording rerun requirements.

## Important APIs and Data Structures

- `EvalCtxt::normalize_opaque_type` is the entry point.
- Uses `TypingMode::{Coherence, Analysis, Borrowck, PostBorrowckAnalysis, PostAnalysis, ErasedNotCoherence}`.
- Uses `OpaqueTypeKey { def_id, args }` for hidden-type storage.
- Uses `register_hidden_type_in_storage`, `add_item_bounds_for_hidden_type`, `structurally_normalize_ty`, `structurally_normalize_const`, and `structurally_instantiate_normalizes_to_term`.
- Uses `AccessedOpaques` rerun hooks through `opaque_accesses`.

## Control Flow

The expected normalization term must be a type, since opaque consts do not exist. In coherence, the solver adds item bounds for the hidden type, adds an ambiguous nested goal, and returns a response that can still fail through those nested bounds.

In `Analysis` and `Borrowck`, the file first checks whether the opaque is local and currently definable. If not, the opaque is treated as rigid. For definable opaques, args are structurally normalized, an `OpaqueTypeKey` is formed, and the expected hidden type is registered in storage. If storage already has a previous hidden type, it is equated with the current expected type. In borrowck, newly registered entries are also equated with the HIR typeck hidden type, replacing erased regions with fresh region variables. Hidden-type item bounds are added before response construction.

In post-borrowck analysis, defined opaques normalize to the known `type_of` value, again replacing erased regions. Other opaques are rigid. In post-analysis, the known `type_of` value is used directly. In erased-not-coherence mode, the opaque is treated as rigid, but local or remote opaque access records possible rerun needs.

## Dependencies

The file depends on typing-mode data from `rustc_type_ir`, region folding, opaque storage delegate APIs, hidden-type item-bound generation, and normal eval-context relation methods.

## Integration Points

- Called by `compute_normalizes_to_goal` for `AliasTermKind::OpaqueTy`.
- Feeds opaque storage entries into `EvalCtxt::compute_external_query_constraints`.
- Interacts with erased canonicalization retry logic in `eval_ctxt/mod.rs` through `AccessedOpaques`.
- Adds hidden-type item bounds as `GoalSource::AliasWellFormed`.

## Risks

Opaque semantics are typing-mode-sensitive and comments acknowledge some unsound or provisional behavior around erased regions in post-borrowck analysis. Structural normalization of args is observable through hidden-type storage reuse, so normalization changes can affect inference. Treating opaques as rigid outside defining scopes is necessary, but erased mode must accurately request reruns when a non-erased mode could define the opaque.

## Test and Build Signals

Tests should cover defining-scope opaque inference in analysis, borrowck reuse of HIR hidden types, non-defining rigid behavior, coherence ambiguity plus item-bound failure, post-analysis normalization, erased-mode rerun recording, and duplicate hidden-type key handling. Build signals include exhaustive typing-mode matching.
