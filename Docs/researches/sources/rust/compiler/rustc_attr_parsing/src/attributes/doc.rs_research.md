# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/doc.rs

## Purpose
Parses `#[doc(...)]` attributes into a rich `DocAttribute` bundle, including rustdoc display options, aliases, doctest controls, cfg display metadata, keyword/attribute docs, and compatibility lints for removed rustdoc options.

## Important APIs/data structures
`DocParser` implements `AttributeParser` and accumulates `DocAttribute` plus `nb_doc_attrs`. Key helpers validate keywords and builtin attribute names, crate-level constraints, aliases, `doc(test(...))`, `doc(cfg(...))`, and `doc(auto_cfg(...))`.

## Control flow
`accept_single_doc_attr` accepts only list form for structured doc attributes; name-value string doc comments are expected to have been handled earlier. Each list item is dispatched by symbol in `parse_single_doc_attr_item`, with macros enforcing no-arg/string/crate-level shapes. `parse_alias` accepts list or name-value aliases and validates characters. `parse_auto_cfg` handles bare toggles, boolean name-value toggles, and hide/show lists. Finalization emits `AttributeKind::Doc` only if at least one doc item was parsed.

## Dependencies
Uses AST literal/style types, `DocAttribute`, cfg parsing helpers, rustdoc-related diagnostics from `crate::errors` and `crate::session_diagnostics`, `feature_err`, and parser wrappers.

## Integration points
Feeds rustdoc and later compiler passes through `AttributeKind::Doc(Box<DocAttribute>)`. It shares cfg parsing with the normal `cfg` parser and relies on target information from `AcceptContext`.

## Risks
Crate-level validation is local and several FIXME comments note duplicated or transitional diagnostics. `check_attribute` currently handles only non-namespaced builtin attribute names.

## Test/build signals
Cover all accepted `doc(...)` forms, invalid crate-level placement, duplicate aliases, alias character restrictions, `doc(test(...))`, cfg simplification, auto-cfg hide/show parsing, and legacy/unknown rustdoc option lints.
