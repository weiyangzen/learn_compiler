# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/method_resolution.rs

## Purpose

`method_resolution.rs` is the entry point and shared infrastructure for rust-analyzer method lookup. It connects inference contexts to the probe/confirm pipeline, provides operator-method lookup, resolves trait associated items to concrete impl items, and builds indexed maps of inherent and trait impls for fast candidate discovery.

## Important APIs/Data Structures

- `MethodResolutionContext` packages the inference context, resolver, parameter environment, traits in scope, edition, enabled unstable features, and call/receiver spans used by probing.
- `CandidateId` identifies callable or constant associated items considered during method or path lookup.
- `MethodCallee` stores the selected function, instantiated generic arguments, and normalized/late-bound-instantiated function signature.
- `MethodError` reports lookup failures: no match, ambiguity, private match, illegal `Self: Sized` on trait objects, or already-reported errors.
- `CandidateSource` is a compact error-reporting source for impl or trait candidates.
- `InferenceContext::lookup_method_including_private`, `lookup_probe`, and `with_method_resolution` provide the method-call-facing API.
- `InferenceTable::lookup_method_for_operator` performs direct trait obligation based lookup for overloaded operators.
- `lookup_impl_const`, `lookup_impl_method_query`, `lookup_impl_assoc_item_for_trait_ref`, and `find_matching_impl` map trait-associated items to the impl item selected by the trait solver.
- `InherentImpls` and `TraitImpls` are salsa-tracked indexes keyed by simplified self type and trait id.

## Control Flow

Method calls enter through `lookup_method_including_private`. It builds a `MethodResolutionContext`, probes for a named method, preserves a private pick when found, confirms the pick into a callable signature, writes receiver adjustments, and records method resolution on the call expression.

Operator lookup bypasses the broad probe stage. It constructs a trait reference from the receiver and optional RHS type, checks that the trait may hold, instantiates the known operator method signature, registers method predicates and well-formedness obligations, and returns an `InferOk<MethodCallee>`.

Trait-associated item lookup first derives a `TraitRef` from the trait function/const substitution, finds a matching impl through `find_matching_impl`, then searches the impl's associated items by name. Builtin derive impls are handled as a separate `Either` branch. `find_matching_impl` normalizes the trait ref, selects an impl, evaluates nested obligations to resolve impl parameters, rejects ambiguous unresolved inference, and returns only user-defined or builtin-derive impl sources.

Impl indexes are collected from crate and block def maps. `InherentImpls` maps simplified self types to inherent impl ids, including impls inside unnamed const blocks. `TraitImpls` maps trait ids to non-blanket impls keyed by simplified self type, blanket impls, and builtin derive impls, while filtering reservation impls.

## Dependencies

The file depends on `probe.rs` and `confirm.rs`, HIR definitions for items, impls, traits, blocks, signatures, def maps, resolver state, crate graph data, lang items, attrs, unstable features, `InferenceContext`/`InferenceTable`, and next-solver components including `InferCtxt`, `ParamEnv`, `TraitRef`, `Obligation`, `ImplSource`, `SimplifiedType`, and `GenericArgs`.

## Integration Points

This module is used by expression inference to resolve method calls and operator overloads. Its impl indexes are consumed by probing and the trait solver to enumerate relevant impls. `lookup_impl_method_query` and `lookup_impl_const` support later phases that need the concrete impl item behind a trait-associated item, including MIR/evaluation paths and semantic queries.

## Risks

Method lookup relies on probe and confirm agreeing on substitutions, receiver adjustments, and obligation timing. The operator path is intentionally narrower than normal method lookup, so semantic drift is possible. Impl indexing by simplified type is a fast reject strategy; incorrect simplification or block/crate traversal can hide candidates or introduce duplicates. Incoherent inherent impl handling assumes only sysroot/lang crates contain the internal attribute. Trait item remapping must splice trait and method generic arguments correctly or dynamic dispatch and impl item lookup can target the wrong callee.

## Test/Build Signals

Signals include method-call inference tests for inherent, trait, object, private, and ambiguous methods; operator overload tests; trait method to impl method remapping; builtin derive method lookup; impls inside unnamed const blocks; block-scoped impl visibility; reservation impl filtering; and sysroot incoherent inherent impl behavior. A successful `hir-ty` build exercises salsa tracked queries for `InherentImpls` and `TraitImpls`.
