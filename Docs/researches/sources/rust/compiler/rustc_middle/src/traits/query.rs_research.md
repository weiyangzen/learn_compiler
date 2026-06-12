# Research: sources/rust/compiler/rustc_middle/src/traits/query.rs

## Purpose

`traits/query.rs` defines canonicalized query input and output types for trait-related operations. It is the shared interface between rustc_middle clients and query providers implemented in `rustc_traits`.

## Important APIs/Data Structures

The `type_op` submodule defines query payloads for user-type ascription, equality, subtyping, predicate proving, normalization, deep normalization, implied outlives bounds, and drop-check outlives. Type aliases such as `CanonicalPredicateGoal`, `CanonicalAliasGoal`, and `CanonicalTypeOp*Goal` wrap `CanonicalQueryInput`. Result structures include `MethodAutoderefSteps`, `DropckOutlivesResult`, `DropckConstraint`, `CandidateStep`, `MethodAutoderefStepsResult`, `MethodAutoderefBadTy`, `NormalizationResult`, and `OutlivesBound`.

## Control Flow

The file does not run solver algorithms; it shapes their inputs and outputs. `DropckOutlivesResult::report_overflows` emits the first recorded drop-check overflow. `DropckConstraint::empty` creates an empty accumulator, and its `FromIterator` implementation merges outlives, destructor-check types, and overflow lists from multiple constraints.

## Dependencies

It depends on canonical query types, query responses, spans, rustc diagnostic errors, the new-solver `solve` module, and core type-system types such as `Ty`, `GenericArg`, `Predicate`, `ParamEnvAnd`, aliases, and regions.

## Integration Points

Providers in `rustc_traits` use these aliases and structs as query signatures. Method lookup uses `MethodAutoderefStepsResult` and `CandidateStep` to describe receiver autoderef paths. Drop checking consumes `DropckConstraint` and reports `DropckOutlivesResult`. Region and inference systems consume `OutlivesBound` values from implied-bound queries.

## Risks

Because these are query keys/results, changing derives, equality, or stable hashing can invalidate incremental behavior or query caching. Autoderef step flags such as `from_unsafe_deref`, `unsize`, and `reachable_via_deref` drive method candidate eligibility and are easy to misuse. Drop-check overflow reporting only reports the first overflow, so providers must preserve enough context.

## Test/Build Signals

Build signals are successful query provider signatures in `rustc_traits`. Test signals include method autoderef tests for raw pointers, `Receiver` vs `Deref`, recursion limits, dropck overflow diagnostics, implied outlives bounds, normalization/deep normalization, and canonical query reuse across inference variables.
