# Research: sources/rust/compiler/rustc_next_trait_solver/src/canonical/mod.rs

## Purpose

`canonical/mod.rs` is the public module surface for solver canonicalization. It canonicalizes goals and responses, instantiates canonical query responses in the caller context, applies returned constraints, and provides helpers for proof-tree canonical state.

## Important APIs and Data Structures

- `canonicalize_goal()` builds a `CanonicalInput` from a `Goal`, opaque storage, and `TypingMode`.
- `canonicalize_response()` delegates response canonicalization.
- `instantiate_and_apply_query_response()` instantiates a canonical response, unifies response values with original inputs, registers external constraints, and returns nested normalization goals plus certainty.
- `make_canonical_state()` and `instantiate_canonical_state()` support proof-tree inspection replay.
- `response_no_constraints_raw()` builds an identity response with no external constraints.
- Internal helpers include `compute_query_response_instantiation_values()`, `unify_query_var_values()`, `register_region_constraints()`, and `register_new_opaque_types()`.

## Control Flow

Callers canonicalize a goal with `canonicalize_goal()`, remembering the original values for each canonical variable. After a canonical query returns, `instantiate_and_apply_query_response()` computes instantiation values, instantiates the response through the delegate, structurally unifies response var values with the originals, and then applies region constraints, opaque hidden types, and nested normalization goals.

Instantiation re-creates universes that were created inside the query and uses original values directly for placeholder-like response variables when possible. Existential variables otherwise become fresh inference variables through the delegate. Region constraints are either old-style outlives/equality constraints or next-generation solver constraints. Duplicate opaque hidden-type registrations are recorded separately.

## Dependencies

The module depends on `Canonicalizer`, `rustc_type_ir` canonical data, `IndexVec`, solver response types, `RelateExt` for structural equality, `eager_resolve_vars`, and the `SolverDelegate` trait for instantiation, relation, region registration, hidden-type storage, and fresh-variable creation.

## Integration Points

This module connects canonical query execution to the rest of the solver. It is used when entering/exiting canonical goals, when building inspect states, and when replaying proof-tree state. It integrates with opaque type registration, leak-check visibility, nested normalization, and both old and next-generation region-constraint paths.

## Risks

Response application assumes unifying original values with response values cannot fail when the query is applied immediately; delayed use can ICE. Incorrect optimization in `compute_query_response_instantiation_values()` could instantiate canonical variables with values from the wrong universe. Region constraint visibility must be combined with caller leak-check visibility. Opaque duplicate handling is intentionally deferred, so diagnostics depend on later checks.

## Test and Build Signals

Signals include successful canonical trait queries, correct propagation of nested normalization goals, leak-check tests with visible and hidden placeholders, opaque hidden-type duplication tests, proof-tree inspection replay, and no ICEs from `unify_query_var_values()` in normal immediate response application.
