# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/diagnostic/mod.rs

## Purpose
Provides shared parsing for diagnostic attributes such as `rustc_on_unimplemented` and `diagnostic::on_*`. It handles directive merging, option validation, diagnostic format strings, and `on(...)` filters.

## Important APIs/data structures
`Mode` identifies the consuming attribute and drives allowed option/placeholder text. Core helpers are `parse_list`, `parse_directive_items`, `merge_directives`, `parse_format_string`, `parse_filter`, and the `InvalidOnClause` diagnostics. It constructs `Directive`, `FormatString`, `Piece`, `FormatArg`, `Filter`, and `Predicate` values from `rustc_hir::attrs::diagnostic`.

## Control flow
Leaf parsers call `parse_list` to reject missing/malformed options, then `parse_directive_items`. Items named `message`, `label`, `note`, `parent_label`, or `on` are parsed according to mode. `on` clauses recursively parse predicates such as `any`, `all`, `not`, flags, and name/value matches. Format strings are run through `rustc_parse_format`; unsupported format features become lints and malformed strings fall back to literal content.

## Dependencies
Depends on `rustc_parse_format`, diagnostic lints, `AcceptContext`, parser wrappers, and `crate::errors` lint payloads.

## Integration points
Used by all diagnostic leaf parsers in this directory. Its produced directives are embedded in `AttributeKind::On*` variants.

## Risks
Placeholder permissions are mode-sensitive, but generic parameter validation is deferred elsewhere. Duplicate merging keeps first `message`/`label` and extends notes, which must stay aligned with downstream expectations.

## Test/build signals
Cover malformed input lints, duplicate options, supported placeholders per mode, format-spec warnings, nested `on` filters, invalid predicates/flags, and mixing rustc and namespaced directives.
