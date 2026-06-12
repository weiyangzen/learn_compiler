# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/specialization.rs

## Purpose
This file decides whether one impl specializes another by proving a subset relationship between their trait refs and where clauses, gated by crate specialization feature flags.

## Important APIs/Data Structures
- `specializes` is the public gate that checks `specialization` or `min_specialization`.
- `specializes_query` is the salsa tracked proof query.
- `specializes_query_cycle` treats cycles as non-specialization.

## Control Flow
The proof loads trait environments and impl signatures, rejects mismatched negative/positive impls, creates an inference context under the specializing impl's parameter environment, freshens the parent impl args, unifies the specializing trait ref with the parent trait ref, registers instantiated parent where clauses as obligations, and requires fulfillment with ambiguity as an error.

## Dependencies
It depends on HIR impl signatures, crate unstable feature queries, generic predicates, next-solver inference, `ObligationCtxt`, `TypingMode`, `Unnormalized`, and `clauses_as_obligations`.

## Integration Points
The solver calls this frequently during trait selection to determine specialization ordering. The outer feature gate avoids creating expensive queries for crates that cannot use specialization.

## Risks
Const impl specialization is marked FIXME. The code assumes well-formed Rust cannot create cycles but still handles erroneous cycles as `false`. Feature gating ignores `#[allow_internal_unstable]` because rust-analyzer lacks the necessary span/internal feature context.

## Test/Build Signals
Specialization tests should observe this through trait solving behavior. Debug logging around `fulfill_implication` provides useful traces when solver obligations fail.
