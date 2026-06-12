# Research: sources/rustfmt/config_proc_macro/src/attrs.rs

## Purpose
Provides helper functions for recognizing and extracting attributes used on `#[config_type]` enum variants.

## Important APIs/data structures
Exports `find_doc_hint`, `is_doc_hint`, `doc_hint`, `find_config_value`, `any_unstable_variant`, `config_value`, `is_config_value`, and `is_unstable_variant`. It operates on `syn::Attribute` and supports `doc_hint = "..."`, `value = "..."`, and marker `unstable_variant`.

## Control flow
Public find/extract helpers scan slices or single attributes, then delegate to private matchers for name-value or path attributes. String extraction accepts only literal string expressions.

## Dependencies
Depends on `syn` metadata shapes, especially `syn::Meta::NameValue`, `syn::Meta::Path`, and `syn::Lit::Str`.

## Integration points
Used by `item_enum.rs` to remove macro-only attributes from emitted variants and to generate doc hints, display/from-str values, serde names, and stable/unstable checks.

## Risks
Malformed attributes silently behave as absent rather than producing diagnostics. Attribute names are fixed strings, so spelling mistakes on variants may produce surprising default values.

## Test/build signals
Indirectly exercised by `tests/smoke.rs` and any main-crate config enums using `#[config_type]`.
