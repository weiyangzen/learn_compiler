# Research: sources/rust/compiler/rustc_trait_selection/src/traits/coherence.rs

## Purpose

This file implements the overlap side of Rust trait coherence for inherent impls and trait impls. It determines whether two impl headers can apply to a common set of types, while accounting for specialization overlap modes, explicit negative impls, implicit negative reasoning, leak checks, and cross-crate ambiguity diagnostics. It also re-exports orphan-checking/coherence helpers from `rustc_next_trait_solver::coherence`.

## Important APIs/data structures

- `ImplHeader<'tcx>` represents the coherence-relevant part of an impl: `impl_def_id`, fresh `impl_args`, `self_ty`, optional `trait_ref`, and instantiated predicates.
- `OverlapResult<'tcx>` carries the unified impl header plus diagnostic metadata: intercrate ambiguity causes, placeholder involvement, and overflowed predicates for next-solver recursion-limit suggestions.
- `overlapping_inherent_impls` and `overlapping_trait_impls` are the public entry points. Both run a fast-reject unification screen before entering inference.
- `overlap` performs the actual intersection test in `TypingMode::Coherence`.
- `impl_intersection_has_impossible_obligation` implements implicit negative reasoning by proving that some combined obligation cannot hold.
- `impl_intersection_has_negative_obligation` handles explicit negative where-clause reasoning.
- `AmbiguityCausesVisitor` walks next-solver proof trees to find reservation impl and coherence-unknowable ambiguity causes.

## Control flow

The public overlap functions first compare impl heads with `DeepRejectCtxt`; impossible unification returns `None` immediately. `overlapping_impls` then chooses a path based on `tcx.next_trait_solver_in_coherence()`: next solver tracks ambiguity in one pass; old solver first checks cheaply without ambiguity tracking, then reruns with tracking only when an overlap was found.

`overlap` optionally rejects via explicit negative impl reasoning, creates an inference context configured for coherence and optional leak-check skipping, constructs normalized fresh headers for both impls in an empty parameter environment, and equates trait refs or self types. The resulting unification obligations are extended with predicates from both impls. If implicit negative reasoning is enabled, the combined obligations are evaluated; a definite impossible obligation means the intersection is empty. A leak check then guards against placeholder leakage. Finally the function collects ambiguity causes, detects placeholder constraints, resolves inference variables in the first header, optionally normalizes it for next-solver diagnostics, and returns `OverlapResult`.

Negative reasoning separately unifies fresh headers, discards region constraints from that unification, plugs remaining infer variables with placeholders, instantiates the first impl parameter environment, elaborates predicates from the second impl, flips predicate polarity where possible, and evaluates the negated predicates in a fresh obligation context.

## Dependencies

The file depends heavily on `rustc_middle::ty`, `rustc_infer::infer`, `rustc_next_trait_solver`, old selection via `SelectionContext`, next-solver proof inspection, `ObligationCtxt`, and diagnostic helpers. It uses `DeepRejectCtxt` as a cheap front-end filter and `SolverDelegateEvalExt` for bounded next-solver may-hold checks. It also relies on `util::elaborate`, normalization extensions, and fulfillment error categories from sibling trait-selection modules.

## Integration points

`mod.rs` re-exports the overlap entry points and diagnostic helpers. Specialization graph construction and coherence checking call these APIs to reject conflicting impls or emit future-compat diagnostics. The ambiguity cause machinery feeds error reporting through `IntercrateAmbiguityCause`. The behavior depends on `OverlapMode`, which controls use of explicit negative impls and implicit negative reasoning.

## Risks

The core risks are soundness and diagnostics. Treating an ambiguous or overflowing obligation as impossible would incorrectly permit overlapping impls, so overflow is conservative. Placeholder/leak-check behavior is subtle and tied to universes. The old solver and next solver intentionally differ, so changes must preserve compatibility in both paths. Negative reasoning currently drops unification region constraints before proving negated clauses, which is documented as a FIXME and may be incomplete for some future negative-coherence designs.

## Test/build signals

Relevant signals are Rust UI tests for coherence, overlapping impls, specialization, negative impls, reservation impl diagnostics, recursion-limit suggestions, and intercrate ambiguity. Build-time sensitivity exists around proof-tree inspection and repeated obligation evaluation, so perf tests involving trait-heavy crates are also meaningful.
