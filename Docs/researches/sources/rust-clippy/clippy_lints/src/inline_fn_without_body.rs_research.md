# Research: sources/rust-clippy/clippy_lints/src/inline_fn_without_body.rs

## Purpose
`inline_fn_without_body.rs` implements `INLINE_FN_WITHOUT_BODY`. It detects `#[inline]` attributes on required trait methods, where the attribute is ignored because there is no method body to inline.

## Important APIs/data structures
The stateless `InlineFnWithoutBody` pass inspects `TraitItemKind::Fn` with `TraitFn::Required`. It uses `find_attr!` to locate the inline attribute span and `DiagExt::suggest_remove_item` to produce a removal suggestion.

## Control flow
`check_trait_item` filters to required trait methods and searches HIR attributes for `Inline`. When present, it emits the lint at the attribute span with a machine-applicable removal suggestion.

## Dependencies
The lint depends on HIR trait item structure, rustc attribute lookup, Clippy diagnostic helpers, and applicability.

## Integration points
`lib.rs` registers it as a late pass. It only targets declarations without bodies; inline attributes on default trait methods or impl methods are outside this lint.

## Risks
The logic is intentionally narrow. Attribute parsing or span shape changes could affect removal precision, especially for multiple attributes or unusual formatting.

## Test/build signals
Tests should cover required trait methods, default method bodies, impl methods, multiple inline forms, and macro-generated trait items. Build signals include HIR trait item and attribute representation changes.
