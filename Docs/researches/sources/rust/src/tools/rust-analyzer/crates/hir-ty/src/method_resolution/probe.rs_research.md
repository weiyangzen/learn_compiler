# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/method_resolution/probe.rs

## Purpose

`method_resolution/probe.rs` enumerates method and associated-item candidates for a receiver type and chooses the best applicable candidate. It implements autoderef-based candidate discovery, inherent and extension trait candidate assembly, private candidate tracking, candidate applicability checks under inference probes, ambiguity handling, and IDE-style enumeration of all candidates.

## Important APIs/Data Structures

- `MethodResolutionContext::probe_for_name` returns one `Pick` for a named method or a `MethodError`.
- `MethodResolutionContext::probe_all` returns visible and private candidate metadata for completion/IDE use.
- `ProbeContext` stores autoderef steps, candidate lists, duplicate impl tracking, private/static near misses, and a `ProbeChoice` strategy.
- `Candidate`, `CandidateKind`, and `CandidateWithPrivate` represent discovered inherent, object, trait, and where-clause candidates.
- `Pick` and `PickKind` represent the selected method with autoderef count, optional autoref/raw-pointer adjustment, receiver type, receiver-step metadata, and shadowed candidates.
- `Mode` distinguishes method-call lookup from path/UFCS lookup.
- `CandidateStep` captures each canonical autoderef receiver step, including unsafe raw-pointer deref status, array unsize status, opaque self markers, and whether the step is reachable through `Deref`.
- `ProbeChoice`, `ProbeForNameChoice`, and `ProbeAllChoice` abstract over "choose one named item" and "collect all relevant items".

## Control Flow

Probing canonicalizes the receiver type and builds candidate steps. In method-call mode it follows `Deref` or, with arbitrary self types, `Receiver`, while recording which steps remain reachable through ordinary deref. It includes raw pointer steps for candidate discovery, flags unsafe raw-pointer derefs so they are skipped for ordinary picking, detects ambiguous type variables/errors at the end of autoderef, and adds an array-to-slice unsize step.

Candidate assembly visits every autoderef step. ADTs, foreign types, dyn trait objects, primitive-like types, refs, raw pointers, arrays, slices, tuples, and params are routed to the appropriate source: inherent impl indexes, incoherent inherent impls, object principal/supertraits, or parameter environment where clauses. Extension candidates are assembled from traits currently in scope. Each candidate is filtered by item name or mode relevance and by whether a method-call candidate has an applicable `self` parameter. Inaccessible inherent candidates are retained separately as private candidates.

Picking iterates reachable, non-error, safe autoderef steps. For each step, it instantiates the canonical step and tries candidates in this order: by-value receiver, shared autoref, mutable autoref, and special `*mut T` to `*const T` raw pointer conversion. Inherent candidates are considered before extension candidates. Candidate applicability is checked inside an inference probe by relating the transformed method receiver type to the current receiver, registering impl/trait/self-type obligations, checking well-formed return types, and rejecting candidates that only work by constraining not-yet-defined opaque types.

When multiple candidates apply, the named lookup strategy can collapse impl candidates from the same trait into one trait pick, or with the `supertrait_item_shadowing` feature choose a subtrait method that shadows supertrait items. Otherwise it reports ambiguity. It also performs arbitrary-self-types shadowing checks for compatibility hazards. The all-candidates strategy records every applicable candidate with visibility instead of short-circuiting.

## Dependencies

This file depends on autoderef support, `MethodResolutionContext`, `InherentImpls`, `TraitImpls`-adjacent candidate indexes, resolver visibility, HIR signatures and trait flags, trait supertrait elaboration, generic predicates, next-solver inference, canonicalization, obligations, trait selection, fast reject simplification, editions, and unstable feature flags.

## Integration Points

`method_resolution.rs` calls `probe_for_name` before confirmation and exposes `probe_all` for callers that need candidate enumeration. The produced `Pick` is the contract consumed by `confirm.rs`: it records the selected candidate kind, autoderef count, receiver adjustment, and receiver-step information needed to commit adjustments and instantiate generics. Candidate assembly integrates directly with `InherentImpls`, incoherent impl scanning, traits in scope, object trait bounds, and parameter environment bounds.

## Risks

Probe intentionally runs many checks in inference transactions and discards constraints. Accidentally committing probe-time variables or obligations would change inference behavior. Autoderef through `Receiver` versus `Deref`, raw-pointer safety filtering, and array unsizing all affect method dispatch order. Edition gates for array and boxed-slice `IntoIterator` behavior are dispatch-sensitive. Opaque type handling is described as hacky and can reject or accept edge cases around not-yet-defined opaque self types. Ambiguity collapse and supertrait shadowing are semantic policy points where small changes alter user-visible method resolution.

## Test/Build Signals

Signals include method lookup tests for autoderef/autoref ordering, mutable and shared receivers, by-value methods on references, raw pointer receiver methods, arbitrary self types, array-to-slice unsizing, dyn object methods, where-clause methods on type params, traits in scope, private inherent methods, ambiguity reporting, subtrait/supertrait item shadowing, pre-2021 array dispatch, pre-2024 boxed-slice dispatch, and opaque self type recursion. IDE completion tests should exercise `probe_all` visibility-preserving enumeration.
