# Research: sources/rust/compiler/rustc_infer/src/infer/projection.rs

## Purpose

This file provides a small old-solver helper for dealing with associated type projections when direct normalization is unavailable. It replaces a projection term with an inference variable and emits an obligation tying the variable to the projection.

## Important APIs/data structures

- `InferCtxt::projection_term_to_infer` is the only API in the file.
- It creates either a fresh type variable or const variable depending on the alias term kind.
- It emits a `ClauseKind::Projection` predicate obligation relating the projection term to the inference term.

## Control flow

The function asserts the next trait solver is not active. It picks a span from the alias term definition, creates an inference variable of matching term kind, builds a projection predicate with that term as the result, wraps it in an `Obligation` with the supplied cause, param-env, and recursion depth, pushes it into the caller-provided obligation vector, and returns the inference term.

## Dependencies

The helper depends on `InferCtxt`, `Term`, `Obligation`, `PredicateObligations`, `ObligationCause`, and `rustc_middle::ty` projection predicate structures.

## Integration points

Opaque item-bound handling uses the same pattern locally when associated type aliases in bounds cannot be normalized from `rustc_infer`. Other old-solver inference paths can call this helper to continue type checking while deferring projection resolution to trait fulfillment.

## Risks

This is explicitly old-solver-only. Calling it with the next solver would violate the debug assertion and likely duplicate solver responsibilities. The generated inference variable is only sound if the projection obligation is registered and fulfilled; dropping the obligation would leave an unconstrained term.

## Test/build signals

Signals include associated type projection tests where normalization is delayed, obligation fulfillment tests, and debug builds that catch accidental next-solver use.
