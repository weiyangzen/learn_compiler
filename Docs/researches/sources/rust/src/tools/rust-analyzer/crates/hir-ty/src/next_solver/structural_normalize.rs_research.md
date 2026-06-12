# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/structural_normalize.rs

## Purpose
This file adds structural normalization helpers to `At<'_, 'db>`. Structural normalization resolves a top-level alias term enough to become structurally usable while registering the required alias-equate obligation.

## Important APIs/Data Structures
- `At::structurally_normalize_ty`
- `At::structurally_normalize_const`
- `At::structurally_normalize_term`
- Shared dependencies are `FulfillmentCtxt`, `NextSolverError`, `Term`, `Ty`, `Const`, and `PredicateKind::AliasRelate`.

## Control Flow
The term helper asserts that callers already resolved inference variables. If the term is not an alias term, it returns it unchanged. Otherwise it creates a fresh inference term of the same kind, registers `AliasRelate(term, new_infer, Equate)`, asks the fulfillment context to try evaluation, and returns the resolved fresh term.

## Dependencies
The file depends on rustc type-ir alias relation direction and term helpers, plus next-solver fulfillment and inference obligation types.

## Integration Points
`ObligationCtxt` exposes these helpers while reusing its fulfillment engine. This is the shallow counterpart to deep normalization and is useful when callers need a rigid head without recursively normalizing every nested alias.

## Risks
The precondition that terms are not inference variables is enforced by assertion. If callers pass unresolved vars in release configurations, behavior depends on later solver resolution. The method only calls `try_evaluate_obligations`, so callers must decide how to handle remaining ambiguity and pending obligations.

## Test/Build Signals
No direct tests are present. Associated type, opaque, and closure-capture normalization tests indirectly depend on structural normalization producing usable head forms.
