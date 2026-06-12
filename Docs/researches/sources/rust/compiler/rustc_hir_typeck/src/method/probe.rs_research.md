# Research: sources/rust/compiler/rustc_hir_typeck/src/method/probe.rs

## Purpose

`probe.rs` implements the search half of Rust method lookup. Given a receiver type, lookup mode, optional method name, optional expected return type, and search scope, it assembles candidate associated items, tests whether each candidate could apply, ranks/collapses matches, and returns a provisional `Pick`. The probing process is transactional: inference state created during candidate testing is discarded, and `confirm.rs` later recomputes and commits the chosen result.

The file also implements the query that computes method autoderef steps, diagnostic method-name/return-type probing, unstable-name collision lint support, ambiguity source reporting, similar-name suggestions, and compatibility logic for arbitrary self types, array/boxed-slice edition behavior, raw pointers, pinned receivers, object methods, trait aliases, and opaque types.

## Important APIs and Data Structures

- `IsSuggestion(pub bool)` marks diagnostic-only probes. Suggestion probes suppress some hard diagnostics and skip expensive failure recovery.
- `ProbeContext<'a, 'tcx>` holds the probing state: `FnCtxt`, span, `Mode`, optional method name, expected return type, canonical autoderef step data, inherent and extension candidate lists, private candidates, static candidates, import scope id, and suggestion mode.
- `Candidate<'tcx>` stores an associated item, its `CandidateKind`, and import ids for trait candidates.
- `CandidateKind<'tcx>` distinguishes inherent impl candidates, object candidates, trait candidates, and where-clause candidates.
- `AutorefOrPtrAdjustment` records the receiver conversion selected by probing: autoref with optional array unsize, `*mut T` to `*const T`, or `Pin` reborrow.
- `Pick<'tcx>` is the provisional winner consumed by `confirm.rs`. It stores the item, `PickKind`, import ids, autoderef count, adjustment, selected self type, unstable candidates, receiver-step metadata, and shadowed candidates.
- `Mode` controls lookup semantics: `MethodCall` performs receiver autoderef and only methods; `Path` does no autoderef and includes associated functions/constants.
- `ProbeScope` controls trait search: a single pre-resolved trait method, traits in scope, or all traits.
- `UnsatisfiedPredicates<'tcx>` collects near-miss obligations for diagnostics.
- `method_autoderef_steps` is the query provider that canonicalizes the receiver autoderef chain.

## Control Flow

Public entry points on `FnCtxt` call `probe_op`. `probe_for_name` searches one named item, `probe_for_name_many` returns all assembled named candidates, and `probe_for_return_type_for_diagnostic` first gathers candidate names with a matching return type and then probes each name.

`probe_op` canonicalizes the receiver and asks `tcx.method_autoderef_steps` for method-call mode. In path mode, it synthesizes a single trivial candidate step. It reports autoderef recursion-limit errors for real probes, converts bad final infer/error types into either no-match diagnostics or inference errors, then opens a probe transaction. Inside that transaction it constructs `ProbeContext`, assembles candidates according to `ProbeScope`, and runs the caller-provided operation, usually `ProbeContext::pick`.

`method_autoderef_steps` builds the receiver autoderef chain. Without arbitrary self types, it follows `Deref`. With arbitrary self types or arbitrary self type pointers, it follows `Receiver` while also tracking which steps are reachable through normal `Deref`. It includes raw pointers, records whether later steps came after an unsafe raw-pointer deref, adds an array-to-slice unsizing step, tracks not-yet-defined opaque self types, notes recursion limit, and returns canonical query responses.

Candidate assembly is split by source. Inherent candidates are gathered for every autoderef step by inspecting ADTs, foreign types, dynamic object principals, type parameters, primitive/incoherent types, and where-clause bounds. Extension candidates are gathered from either traits in scope or all traits. Trait aliases are expanded. Static associated values without an applicable self receiver are recorded as static candidates for diagnostics rather than used as method candidates.

`pick` calls `pick_core`; if it fails and this is not a suggestion probe, it preserves static/private candidate data, resets state, assembles all traits for diagnostics, finds out-of-scope traits that would have worked, checks private candidates, probes for a similar candidate, and returns `MethodError::NoMatch`.

`pick_core` searches stable candidates first while recording unstable candidates, then searches again including unstable candidates if no stable candidate applies. `pick_all_method` walks autoderef steps reachable by normal `Deref`, skips error and unsafe raw-pointer deref steps, instantiates the step type, and tests receiver forms in Rust method priority order: by-value, shared autoref, mutable autoref, const pointer conversion, and pin reborrow. It also checks arbitrary-self-type shadowing cases.

`consider_probe` is the core applicability test. It snapshots inference, builds an `ObligationCtxt`, transforms the candidate receiver type from either impl type or method signature, relates it to the probed receiver using mode-specific variance, registers impl or trait obligations, applies array/boxed-slice edition dispatch exclusions, optionally compares return type for diagnostic probes, evaluates obligations, collects unsatisfied predicates, performs opaque-type rejection for the next solver, runs a leak check, and returns `Match`, `NoMatch`, or `BadReturnType`.

When multiple candidates apply, `consider_candidates` first tries to collapse candidates that all correspond to the same trait into one trait pick. After unstable filtering, it may collapse to a subtrait pick under the `supertrait_item_shadowing` feature and record shadowed candidates. Otherwise it returns an ambiguity with `CandidateSource` values.

## Dependencies

The file depends on `FnCtxt` for inference transactions, canonicalization, instantiation, type relation, normalization, obligation evaluation, trait solver access, stability evaluation, source/HIR context, and associated item lookup through `associated_value`.

Visible rustc dependencies include:

- `rustc_hir_analysis::autoderef::Autoderef` for deref and receiver-chain computation.
- `rustc_trait_selection::traits` and solver APIs for obligations, selection, method autoderef query types, and goal evaluation.
- `rustc_middle::ty` for candidate item metadata, trait refs, generic args, type kinds, predicates, alias/opaque handling, and supertrait traversal.
- `rustc_middle::ty::fast_reject` for quick candidate filtering against param where-clause bounds.
- `rustc_middle::middle::stability` for unstable-candidate filtering and lint hints.
- `rustc_span::edit_distance` and HIR attributes for similar-name, doc-alias, and confusable suggestions.
- `suggest::all_traits` for all-traits diagnostic probing.

## Integration Points

`mod.rs` uses `probe_for_name` through `lookup_probe` and `lookup_probe_for_diagnostic`, and consumes `PickResult` as either a selected method or a `MethodError`.

`confirm.rs` consumes `Pick` fields to replay autoderef, apply the selected receiver adjustment, instantiate args and method signatures, register obligations, and emit shadowing/import lints.

`prelude_edition_lints.rs` consumes `PickKind`, autoderef count, selected adjustment, selected self type, and import ids to generate edition migration suggestions.

The query provider `method_autoderef_steps` integrates with `TyCtxt` query infrastructure through `CanonicalMethodAutoderefStepsGoal` and `MethodAutoderefStepsResult`.

Diagnostic integration includes static candidate collection, private candidate detection, unsatisfied predicate collection, out-of-scope trait discovery, unstable name collision lints, and similar candidate lookup.

## Risks

Probe and confirm must stay behaviorally synchronized. Probing intentionally erases regions and discards inference state, while confirmation later commits concrete variables, obligations, and adjustments. Any mismatch in receiver transformation or generic instantiation can produce unstable or incorrect method resolution.

Candidate priority is compatibility-sensitive. The ordering of by-value, shared ref, mutable ref, const pointer, and pin reborrow mirrors Rust method lookup rules. Changes can silently alter which method existing code calls.

Edition exceptions for arrays and boxed slices are embedded in trait candidate applicability. Moving or weakening these checks can break pre-2021 or pre-2024 compatibility.

Arbitrary self types introduce dual `Receiver` and `Deref` chains plus shadowing detection. The code comments identify niche cases where shadowing may not be detected, and future changes to receiver-step accounting can affect compatibility errors.

Opaque types under the next solver are handled by targeted rejection logic rather than a fully general model. This is not described as soundness-critical, but it affects ambiguity and acceptance for not-yet-defined opaques.

Diagnostics are intertwined with search. Suggestion mode deliberately changes behavior by suppressing some errors and avoiding recovery probes. Accidentally using suggestion mode for real lookup, or vice versa, would change emitted errors or type checking decisions.

## Test and Build Signals

Important tests include method lookup priority, autoderef recursion limits, unknown receiver type inference errors, raw pointer receiver diagnostics, trait-method lookup through imports and all-traits diagnostics, private method errors, static associated function near misses, return-type-based suggestions, similar-name/doc-alias suggestions, unstable name collisions, trait alias candidates, object method calls, where-clause candidates, supertrait item shadowing, arbitrary self type receiver chains, pin ergonomics, opaque type method calls, and array/boxed-slice `into_iter` edition behavior.

The file references known test areas in comments, including `method-probe-no-guessing`, `tests/ui/methods/leak-check-disquality.rs`, and `tests/ui/methods/method-two-trait-defer-resolution-1.rs`.

Build failures are likely around rustc internal API shifts in canonical queries, trait selection, obligation evaluation, associated item metadata, `Autoderef`, stability APIs, or HIR attribute access.
