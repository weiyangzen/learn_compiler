# Research: sources/rust/compiler/rustc_type_ir/src/solve/mod.rs

## Purpose

This file defines the shared data model for the next trait solver: canonical query inputs and responses, no-solution and rerun signaling, goals, candidate sources, external constraints, certainty/ambiguity metadata, opaque-type rerun tracking, and small solver-specific enums.

## Important APIs/data structures

- `CanonicalInput`, `CanonicalResponse`, `QueryResult`, and `QueryResultOrRerunNonErased` define solver query boundaries.
- `NoSolution`, `RerunNonErased`, `NoSolutionOrRerunNonErased`, and `RerunResultExt` model hard failure versus retry-after-erased-canonicalization.
- `SmallCopyList<T>` stores up to three unique copy values and escalates to `None` when union would exceed capacity.
- `RerunCondition<I>`, `RerunReason`, and `AccessedOpaques<I>` track when erased-mode solving must bail or rerun due to opaque type access.
- `Goal<I, P>` pairs a predicate with a parameter environment and provides `new` and `with`.
- `GoalSource` explains why a nested goal exists and feeds cycle-kind decisions.
- `QueryInput<I, P>` wraps the goal plus predefined opaques in the current body.
- `CandidatePreferenceMode`, `CandidateSource<I>`, `ParamEnvSource`, `AliasBoundKind`, `BuiltinImplSource`, and `FetchEligibleAssocItemResponse<I>` classify candidate assembly outcomes.
- `Response<I>` carries `Certainty`, canonical variable values, and external constraints.
- `ExternalRegionConstraints<I>` supports old region constraints and next-generation `RegionConstraint`.
- `ExternalConstraintsData<I>` bundles region constraints, opaque type definitions, and nested normalization goals.
- `VisibleForLeakCheck`, `NestedNormalizationGoals<I>`, `Certainty`, `MaybeInfo`, `MaybeCause`, `OpaqueTypesJank`, `StalledOnCoroutines`, `AdtDestructorKind`, and `SizedTraitKind` carry solver metadata.

## Control flow

Most code is data construction and merging. `RerunCondition::merge` combines opaque-access conditions, escalating to `Always` if the compact list overflows or an unconditional rerun appears. `AccessedOpaques::update` merges rerun state and then calls `should_bail`, allowing erased-mode callers to abandon work early.

`ExternalConstraintsData::new` chooses old or next-generation region constraint storage based on `cx.assumptions_on_binders()`. `Certainty::and`, `MaybeInfo::and`, and `MaybeCause::and` combine nested subgoal results; `MaybeInfo::or` and `MaybeCause::or` combine alternative candidates while preserving overflow diagnostics where possible. `VisibleForLeakCheck::{and, or}` merge leak-check visibility conservatively.

`CandidatePreferenceMode::compute` selects marker-style candidate preference for sizedness, auto, and default traits; otherwise it uses the default preference.

## Dependencies

The file depends on `inspect.rs`, `RegionConstraint`, `PathKind`, interner-associated types, canonical query types, language items for sized traits, typing modes, and derive macros for folding/visiting/lifting/stable hashing.

## Integration points

These types are the public contract between solver evaluation, search graph caching, relation code, diagnostics, and compiler query infrastructure. `relate/solver_relating.rs` emits `Goal`s from type relation. `region_constraint.rs` supplies the next-generation external region formula. Search graph delegates use `Certainty` and `PathKind` to classify ambiguity, overflow, and cycles.

## Risks

Changing merge semantics can alter solver completeness, diagnostics, or cache behavior. `SmallCopyList` intentionally escalates to an unconditional rerun when more than three opaque IDs are needed, which is conservative but can reduce performance. `ExternalRegionConstraints::NextGen` uses boolean region constraints, so callers must respect `is_true`/`is_empty` semantics rather than assuming a flat vector. Opaque-type jank and stalled-coroutine flags are intentionally nuanced and easy to propagate incorrectly.

## Test/build signals

Signals include next-solver query tests, opaque type rerun tests in erased and analysis modes, certainty/overflow diagnostics, candidate preference tests for marker and sizedness traits, leak-check visibility tests, and `-Zassumptions-on-binders` tests that select `ExternalRegionConstraints::NextGen`.
