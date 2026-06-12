# Research: sources/rust/src/tools/clippy/clippy_lints/src/inline_fn_without_body.rs

## Purpose
This file implements `INLINE_FN_WITHOUT_BODY`, warning when `#[inline]` is applied to required trait methods that have no body.

## Important APIs/Data Structures
`InlineFnWithoutBody` is a `LateLintPass`. `check_trait_item` uses `TraitItemKind::Fn` with `TraitFn::Required` and `find_attr!` to locate inline attributes.

## Control Flow
For each trait item, the pass checks whether it is a required method and whether it has an `Inline` attribute. If so, it emits a diagnostic at the attribute span and uses `DiagExt::suggest_remove_item` to remove the attribute.

## Dependencies
The implementation depends on HIR trait items, attribute lookup, and Clippy diagnostic extension helpers.

## Integration Points
This standalone correctness lint focuses on ignored attributes in trait declarations, leaving provided trait methods and impl methods alone.

## Risks
The lint assumes `#[inline]` is ineffective without a method body. Attribute span removal must be accurate for different inline attribute forms.

## Test/Build Signals
Tests should cover required trait methods, provided trait methods, impl methods, `#[inline]`, `#[inline(always)]`, multiple attributes, and macro-expanded trait declarations.
