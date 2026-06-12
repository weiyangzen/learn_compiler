# Research: sources/rust/src/tools/rustfmt/config_proc_macro/src/attrs.rs

## Purpose
This module centralizes parsing and classification of custom attributes used on `#[config_type]` enum variants.

## Important APIs/Data Structures
Public helpers include `find_doc_hint`, `is_doc_hint`, `doc_hint`, `find_config_value`, `any_unstable_variant`, `config_value`, `is_config_value`, and `is_unstable_variant`. Internal helpers recognize `syn::Meta::NameValue` and `syn::Meta::Path` forms and extract string literal values.

## Control Flow
Callers pass slices of `syn::Attribute`. The module filters attributes by name, returns the first matching string value for `doc_hint` or `value`, and reports whether any `unstable_variant` marker exists.

## Dependencies
The only external dependency is `syn`, specifically `Attribute`, `Meta`, `MetaNameValue`, `Expr::Lit`, and `Lit::Str`.

## Integration Points
`item_enum.rs` uses these helpers to remove macro-only attributes from emitted variants, compute documentation hints, map display/from-string values, and mark variants as stable or unstable.

## Risks
Only name-value string literals are accepted for `doc_hint` and `value`; malformed or non-string attributes are silently ignored. Duplicate attributes resolve to the first match, which may hide ambiguity.

## Test/Build Signals
The smoke test exercises macro expansion using `doc_hint`; deeper confidence comes from compiling config enums that use all three supported attributes.
