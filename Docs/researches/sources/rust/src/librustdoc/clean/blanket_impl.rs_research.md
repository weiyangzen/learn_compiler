# Research: sources/rust/src/librustdoc/clean/blanket_impl.rs

## Purpose
This module synthesizes rustdoc items for blanket trait implementations that apply to a documented type. It discovers visible blanket impls and renders applicable ones as synthetic impl blocks.

## Important APIs/data structures
The entry point is `synthesize_blanket_impls(cx, item_def_id)`. It uses `tcx.visible_traits()`, `tcx.trait_impls_of(...).blanket_impls()`, inference contexts, `evaluate_obligation`, and `cx.generated_synthetics`. Produced items are `clean::Item` values containing `clean::Impl` with `ImplKind::Blanket`.

## Control flow
For each visible reachable trait, the function skips traits already generated for the target type. It iterates only blanket impls, requires the impl self type to be a type parameter, freshens arguments for the item and impl, and equates the impl self type with the target type. It then evaluates each instantiated predicate plus the trait ref; obligations that may apply, or canonical overflow, keep the impl candidate alive. Passing candidates are recorded in `generated_synthetics` and converted into cleaned impl items with associated items.

## Dependencies
The module depends on rustc inference, trait obligation evaluation, type normalization escape hatches through `skip_norm_wip`, HIR safety, `ThinVec`, tracing, and clean conversion helpers for types, generics, trait refs, and associated items.

## Integration points
The synthetic blanket impls are part of rustdoc's cleaned item graph and are rendered alongside real impls. The deduplication set is shared with other synthetic impl generation so auto-trait and blanket-trait displays do not duplicate each other.

## Risks
The code explicitly drops equality obligations after type matching, with a FIXME noting possible false positives. Treating canonical overflow as acceptable avoids hiding complex impls but can also render impls that are not provably applicable. The rendered `trait_` and `for_` use identity-instantiated forms rather than fully post-inference forms, another noted precision risk.

## Test/build signals
Rustdoc tests for blanket impl visibility and associated item rendering are the best signal. Regressions often appear as extra, missing, or incorrectly parameterized impl blocks in generated documentation.
