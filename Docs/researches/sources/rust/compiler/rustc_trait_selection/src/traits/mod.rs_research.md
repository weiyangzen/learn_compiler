# Research: sources/rust/compiler/rustc_trait_selection/src/traits/mod.rs

## Purpose

This is the module root and public facade for `rustc_trait_selection::traits`. It declares submodules, re-exports core trait-selection APIs, defines shared fulfillment error types, provides parameter-environment normalization and constant evaluation helpers, and registers trait-selection query providers.

## Important APIs/data structures

- Module declarations expose trait-system areas such as coherence, const evaluatability, dyn compatibility, effects, fulfillment, normalization, projection, selection, specialization, vtable, and well-formedness.
- Re-exports make `ObligationCtxt`, `FulfillmentContext`, `SelectionContext`, overlap APIs, normalization extensions, specialization APIs, dyn compatibility APIs, and utility functions available from the trait module root.
- `FulfillmentError<'tcx>` holds the failed obligation, its `FulfillmentErrorCode`, and the root obligation for diagnostics.
- `FulfillmentErrorCode` categorizes cycles, selection failures, projection mismatches, subtype errors, const equality errors, and ambiguity/overflow.
- `SkipLeakCheck` controls leak-check behavior in overlap/future-compat passes.
- `TraitQueryMode` distinguishes standard from canonical trait queries.
- Public helpers include `predicates_for_generics`, `type_known_to_meet_bound_modulo_regions`, `normalize_param_env_or_error`, `deeply_normalize_param_env_ignoring_regions`, `evaluate_const`, `try_evaluate_const`, and `impossible_predicates`.

## Control flow

Generic bounds are converted into predicate obligations by `predicates_for_generics`, which normalizes each clause through a caller-supplied function and attaches per-bound causes. `type_known_to_meet_bound_modulo_regions` builds a trait ref and evaluates it conservatively; in old-solver ambiguity it probes a fulfillment context and accepts only if no inference changed.

Parameter-environment normalization elaborates caller bounds, optionally normalizes anon consts for backward compatibility, returns early when no aliases remain, and otherwise performs a two-phase normalization: non-`TypeOutlives` predicates first in the elaborated unnormalized environment, then outlives predicates in an environment containing normalized non-outlives predicates. Next-solver global mode keeps param-env normalization lazy. A separate next-solver-only deep normalization helper ignores region errors for higher-ranked-assumption limitations.

`try_evaluate_const` resolves const variables, classifies simple const kinds, and evaluates unevaluated constants with special handling for anonymous const kinds: generic const expressions, repeat expression counts, generic const args, min const generics, and non-type-system constants. It selects an appropriate typing environment, erases regions, calls `const_eval_resolve_for_typeck`, and maps CTFE results to `EvaluateConstErr`. `evaluate_const` wraps that result into either a value, an error const, or the original generic const.

Impossible-predicate helpers instantiate predicates, normalize them with the next solver in a fully monomorphized environment, register obligations, and return true only for true errors rather than ambiguity. Associated-item impossibility filters predicates to those referencing only parent generics and checks them in coherence mode.

## Dependencies

This root depends on almost every sibling traits module plus `rustc_infer`, `rustc_middle::ty`, query providers, inference/region helpers, and error reporting. Const evaluation depends on MIR CTFE result types and typing environments. Provider registration depends on specialization, vtable, dyn compatibility, and impossible-predicate query functions.

## Integration points

Downstream compiler code generally imports trait-selection functionality through this module. `provide` installs specialization graph, specialization queries, dyn compatibility providers, vtable providers, impossible predicate checks, and associated item impossibility checks. The shared error enums are produced by `fulfill.rs` and consumed by diagnostics. Const evaluation helpers are used by normalization, const evaluatability, and fulfillment.

## Risks

This file is a high-blast-radius facade. Re-export changes can affect many crates. Parameter-env normalization contains documented hacks around lazy normalization, const backward compatibility, and region handling; small changes can alter trait matching. `try_evaluate_const` has many feature-sensitive branches and intentionally uses post-analysis typing environments in places where the comments note technical compromises. Impossible-predicate logic must remain conservative around ambiguity.

## Test/build signals

Signals include full compiler bootstrap, trait-selection query tests, param-env normalization tests, associated type/const normalization, const generics UI tests, specialization/vtable tests, dyn compatibility tests, impossible associated item tests, and old/new solver comparison suites.
