# Research: sources/rust/compiler/rustc_infer/src/traits/engine.rs

## Purpose
This file defines the trait-engine abstraction used by inference clients to register and evaluate predicate obligations. It separates obligation production from concrete old/new solver fulfillment implementations.

## Important APIs/Data Structures
`ScrubbedTraitError` classifies trait evaluation failure as true error, ambiguity, or old-solver cycle. `TraitEngine` defines methods for registering predicates, evaluating pending obligations, collecting remaining errors, checking pending state, and draining stalled coroutine obligations. `FromSolverError` converts solver-specific errors into engine-facing error types.

## Control Flow
`register_bound` constructs a single-parameter trait reference for `ty: Trait` and forwards it as a predicate obligation. `register_predicate_obligations` iterates a list into `register_predicate_obligation`. `evaluate_obligations_error_on_ambiguity` first tries evaluation; if no hard errors are found, it converts remaining ambiguous obligations into errors via `collect_remaining_errors`.

## Dependencies
The file depends on `rustc_middle::ty`, `DefId`, `InferCtxt`, and obligation types from the local traits module.

## Integration Points
Fulfillment contexts and solver-backed engines implement `TraitEngine`. Type relations and normalization routines produce `PredicateObligations` that are later registered through this abstraction.

## Risks
The trait deliberately abstracts error shape; callers using scrubbed errors lose diagnostic detail. Implementors must keep the distinction between ambiguity and true error correct, especially for APIs that choose whether ambiguity is fatal.

## Test/Build Signals
Signals include trait fulfillment tests, ambiguity diagnostics, coroutine stalled-obligation tests, and builds of concrete trait engine implementations outside this file.
