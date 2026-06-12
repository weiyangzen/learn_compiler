# Research: sources/rust/compiler/rustc_traits/src/evaluate_obligation.rs

## Purpose
This file implements the old-solver `evaluate_obligation` query, returning whether a canonical predicate obligation can be proven, disproven, or overflows.

## Important APIs/Data Structures
The provider is `evaluate_obligation`, using `CanonicalPredicateGoal`, `EvaluationResult`, `OverflowError`, `SelectionContext`, and `TraitQueryMode::Canonical`.

## Control Flow
The query asserts the next solver is not globally enabled, builds an inference context from the canonical goal, extracts `ParamEnvAnd<predicate>`, applies the sizedness fast path when available, then evaluates the root obligation through a canonical-mode selection context.

## Dependencies
Dependencies include `TyCtxtInferExt`, `Obligation`, `ObligationCause`, `sizedness_fast_path`, and trait-selection evaluation logic.

## Integration Points
`provide` installs the query provider. Other compiler components use it for quick trait predicate evaluation under canonicalization, especially where full fulfillment is unnecessary.

## Risks
Fast-path changes can make evaluation disagree with selection. The explicit old-solver assertion means this file must be bypassed or replaced when the next solver is globally active.

## Test/Build Signals
Trait solver UI tests, overflow tests, and sizedness checks validate behavior. Build signals include provider signature compatibility with `rustc_middle::query::Providers`.
