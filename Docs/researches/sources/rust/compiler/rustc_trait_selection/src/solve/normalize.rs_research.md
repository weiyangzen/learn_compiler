# Research: sources/rust/compiler/rustc_trait_selection/src/solve/normalize.rs

## Purpose
This file implements alias normalization using the next trait solver. It provides shallow normalization compatible with older solver behavior, deep normalization that fulfills generated obligations, and a best-effort normalization pass for diagnostics.

## Important APIs and Data Structures
- `normalize` returns `Normalized<T>` with a normalized value plus obligations.
- `deeply_normalize`, `deeply_normalize_with_skipped_universes`, and `deeply_normalize_with_skipped_universes_and_ambiguous_coroutine_goals` normalize all aliases and then fulfill resulting obligations.
- `deeply_normalize_for_diagnostics` recursively normalizes what it can without failing diagnostics.
- `ReplaceAliasWithInfer` replaces aliases with inference terms when regular normalization cannot fold the value.
- `DeeplyNormalizeForDiagnosticsFolder` commits successful normalization of individual types/consts and otherwise recurses.

## Control Flow
`normalize_with_universes` resolves variables, then uses `rustc_next_trait_solver::normalize::NormalizationFolder`. For each alias term, it creates an inference term, evaluates an `AliasRelate` goal through `SolverDelegate`, resolves the inferred result, and records stalled ambiguous goals. If folding fails, `ReplaceAliasWithInfer` walks the original value and replaces non-escaping aliases with inference terms while registering `AliasRelate` obligations; aliases with escaping bound vars keep their original term and register a replaced obligation. Deep normalization first calls this shallow normalizer, registers all obligations in `FulfillmentCtxt`, evaluates them, optionally drains stalled coroutine goals, and errors on remaining ambiguities. Diagnostic normalization tries to commit each type/const normalization independently and falls back to recursive folding on failure.

## Dependencies
The module depends on `rustc_next_trait_solver` normalization and solver evaluation traits, `rustc_infer` obligation and fulfillment traits, `rustc_middle::ty` folding APIs, local `FulfillmentCtxt`, `SolverDelegate`, `Certainty`, `BoundVarReplacer`, and `ScrubbedTraitError`.

## Integration Points
Region environment construction uses deep normalization for type-outlives bounds. Fulfillment error derivation uses diagnostic deep normalization before reporting selected obligations. Other trait-selection callers use `normalize` where they need old-solver-like behavior with returned obligations.

## Risks
The distinction between shallow normalization, deep normalization, escaping bound vars, and ambiguous inference is subtle. The code asserts no escaping bound vars for `deeply_normalize`. Coroutine-stalled goals are special-cased only in the extended deep-normalize entry point. Replacing aliases with inference variables can affect downstream obligation shape and diagnostics.

## Test and Build Signals
Associated type normalization, alias equality, opaque alias, higher-ranked alias, and coroutine-related next-solver tests are key. Region tests involving normalized outlives bounds also exercise this file. Build checks catch fold API and solver trait signature drift.
