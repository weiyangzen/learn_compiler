# Research: sources/rust/src/librustdoc/clean/auto_trait.rs

## Purpose
This module synthesizes rustdoc `clean::Item` impl blocks for auto traits. It documents automatically inferred positive and negative auto-trait behavior, and adds a special negative-style display for unsized types and `Sized`.

## Important APIs/data structures
The public entry point is `synthesize_auto_trait_impls(cx, item_def_id)`. Internally, `synthesize_auto_trait_impl` calls `rustc_trait_selection::traits::auto_trait::AutoTraitFinder`. `DiscardPositiveImpls` controls whether positive results should be emitted. `clean_param_env` converts inferred parameter environments and region data into `clean::Generics`. `clean_region_outlives_constraints` flattens region inference constraints into region where-predicates.

## Control flow
The top-level function gets the item's type and typing environment, iterates over `cx.auto_traits`, and attempts to synthesize one impl per trait while deduplicating via `cx.generated_synthetics`. For negative impls it uses the original type generics without predicates so the rendered impl is unconditional. For positive impls it cleans inferred generics and predicates. Region constraints are converted by building a dependency graph of region variables and concrete regions, eliminating variables, then emitting early-bound lifetime outlives predicates.

## Dependencies
This module depends on rustc type context, HIR safety, inference region constraints, auto-trait selection, `FxIndexMap`/`FxIndexSet`, `ThinVec`, tracing instrumentation, and many `crate::clean` conversion helpers. It operates through `DocContext`.

## Integration points
Generated items enter rustdoc's cleaned item model as `clean::ImplItem` with `ImplKind::Auto` and `ItemId::Auto`. The results integrate with later rendering and with the shared synthetic-impl deduplication set also used by blanket impl synthesis.

## Risks
The comments call out known FIXME areas around leaked inference regions and placeholder regions from `AutoTraitFinder`. Incorrect region flattening can render missing or overstrong lifetime bounds. Deduplication by `(ty, trait_def_id)` means ordering with other synthetic impl generation matters. Negative impl rendering intentionally discards predicates; changing that would alter user-facing semantics.

## Test/build signals
Signals come from rustdoc UI tests around auto traits, `Sized`, negative impls, and lifetime bounds. Compiler debug assertions in generic parameter handling can catch unexpected synthetic or anonymous parameters during debug builds.
