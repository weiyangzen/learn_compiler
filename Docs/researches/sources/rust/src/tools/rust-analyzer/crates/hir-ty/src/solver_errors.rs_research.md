# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/solver_errors.rs

## Purpose
This file converts detailed next-solver fulfillment errors into compact diagnostics that `hir` can pass to IDE diagnostics.

## Important APIs/Data Structures
- `SolverDiagnostic` stores a `Span` and `SolverDiagnosticKind`.
- `SolverDiagnosticKind::TraitUnimplemented` stores the failed trait predicate and optional root trait predicate.
- `StoredTraitPredicate` stores a `StoredTraitRef` plus predicate polarity and can reconstruct a `TraitPredicate`.
- `SolverDiagnostic::from_fulfillment_error` is the conversion entry point.

## Control Flow
Conversion ignores dummy spans. It currently handles only `FulfillmentErrorCode::Select(SelectionError::Unimplemented)`. For trait-clause obligations, it stores the immediate failed predicate and, when the root obligation is also a trait clause, stores that as context.

## Dependencies
The file depends on type fold/visit derive macros, `PredicatePolarity`, next-solver predicates/clauses, stored trait refs, fulfillment errors, and selection errors.

## Integration Points
It is a diagnostic adapter between solver internals and user-facing IDE diagnostics. The stored forms allow diagnostics to survive outside the original inference lifetime.

## Risks
The conversion is intentionally narrow; many solver error categories return `None` and therefore produce no solver diagnostic through this path. Dummy spans suppress diagnostics, so callers must provide meaningful causes. Root predicate extraction is best-effort and only handles trait clauses.

## Test/Build Signals
Diagnostics tests indirectly exercise this file through trait-unimplemented scenarios. The comment points to `next_solver::infer::errors` as the richer upstream conversion layer.
