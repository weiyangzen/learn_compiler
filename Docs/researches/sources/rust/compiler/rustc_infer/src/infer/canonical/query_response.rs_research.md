# Research: sources/rust/compiler/rustc_infer/src/infer/canonical/query_response.rs

## Purpose

This file creates canonical query responses and instantiates them back into caller inference contexts, including trait fulfillment results, region constraints, certainty, and opaque type mappings.

## Important APIs/Data Structures

Important methods include `make_canonicalized_query_response`, `make_query_response_ignoring_pending_obligations`, `instantiate_query_response_and_region_obligations`, `instantiate_nll_query_response_and_region_obligations`, `query_response_instantiation`, `query_response_instantiation_guess`, and `unify_canonical_vars`. The free function `make_query_region_constraints` converts infcx region data into query constraints.

## Control Flow

Response creation evaluates trait obligations, rejects true errors, scrapes region obligations/assumptions, computes certainty, drains opaque types, and canonicalizes the `QueryResponse`. Instantiation creates a universe map, guesses result canonical variable values from original inputs, creates fresh vars where needed, replays opaque-type equations, unifies the guess with actual result values, and registers or returns region constraints depending on the API variant.

## Dependencies

The file depends on canonical instantiation helpers, trait engines, `NoSolution`, region constraint data, `PredicateObligations`, `ObligationCause`, `InferCtxt::at`, and many `rustc_middle::ty` canonical types.

## Integration Points

It is the bridge between canonical trait queries and local inference. NLL uses the specialized variant to collect query outlives constraints directly instead of registering legacy infcx constraints.

## Risks

Ambiguity handling must distinguish true errors from unresolved obligations. Region constraint polarity is converted from subregion to outlives form. Opaque types may need equality rather than direct registration to handle self-constrained hidden types.

## Test/Build Signals

Signals include trait query success/ambiguity behavior, NLL region constraint output, opaque type tests, and canonical response replay under old and next trait solvers.
