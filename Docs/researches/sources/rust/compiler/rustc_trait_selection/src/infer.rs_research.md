# Research: sources/rust/compiler/rustc_trait_selection/src/infer.rs

## Purpose
This file extends `rustc_infer::infer` with trait-selection-aware inference helpers. It reexports the base inference API and adds convenience methods for equality probing, trait checks modulo regions, shallow trait implementation checks, and canonical trait query execution.

## Important APIs and Data Structures
- `InferCtxtExt` adds `can_eq`, `type_is_copy_modulo_regions`, `type_is_clone_modulo_regions`, `type_is_use_cloned_modulo_regions`, `type_is_sized_modulo_regions`, `type_implements_trait`, and `type_implements_trait_shallow`.
- `InferCtxtBuilderExt::enter_canonical_trait_query` is a canonical-query helper that instantiates a canonical key, runs an operation under an `ObligationCtxt`, and produces a canonical query response.
- The file uses `Obligation`, `ObligationCause`, and `ObligationCtxt` as the bridge between inference operations and trait obligation fulfillment.

## Control Flow
`can_eq` runs equality in a probe, registers any resulting obligations, and returns true only when fulfillment succeeds. The `type_is_*_modulo_regions` helpers resolve vars, look up lang items, and delegate to `type_known_to_meet_bound_modulo_regions`. `type_implements_trait` constructs a `TraitRef` and evaluates it as a trait obligation. `type_implements_trait_shallow` registers an obligation in a diagnostic obligation context, evaluates it in a probe, and returns `None` only when the original self-type trait bound itself failed. `enter_canonical_trait_query` builds a fresh canonical inference context, executes the supplied operation, and canonicalizes obligations plus result.

## Dependencies
The module depends on `rustc_infer` canonical/inference primitives, `rustc_middle::ty` foldable/type APIs, lang items for built-in traits, `NoSolution` query errors, and trait query evaluation from `crate::traits::query::evaluate_obligation`.

## Integration Points
Other trait-selection modules use these extension methods instead of manually wiring `ObligationCtxt` and canonical responses. The builder extension is a standard entry point for canonical trait queries. Shallow trait checks support callers that need to know whether an impl head exists without requiring every nested obligation to hold.

## Risks
Several helpers intentionally ignore or collapse region distinctions, so they are appropriate only for modulo-region checks. `type_implements_trait` is documented as less safe for higher-ranked cases than direct obligation construction. Shallow checks depend on matching the original failed predicate by equality inside the same probe, so changes in error derivation may affect behavior.

## Test and Build Signals
Trait query tests, inference UI tests, and canonical query tests should cover these paths. Build failures will catch signature drift with `rustc_infer` or `ObligationCtxt`. Behavioral regressions usually show up as changed ambiguity/error results in trait selection.
