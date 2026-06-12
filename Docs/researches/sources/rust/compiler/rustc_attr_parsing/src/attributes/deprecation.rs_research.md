# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/deprecation.rs

## Purpose
This file parses `deprecated` attributes into structured deprecation metadata, including since-version, note, and optional suggestion fields.

## Important APIs and Data Structures
`DeprecatedParser` implements `SingleAttributeParser` for `sym::deprecated`. It produces `AttributeKind::Deprecated { deprecation, span }`, where `Deprecation` contains `DeprecatedSince`, optional note symbol, and optional suggestion symbol. Helper `get` validates a unique name-value argument and returns an identifier-valued string.

## Control Flow
`convert` accepts word form, list form, or name-value shorthand. List form recognizes `since`, `note`, and, when gated, `suggestion`, rejecting unknown keys and duplicates. Name-value form maps directly to `note`. In staged API mode, missing `since` or `note` emits diagnostics; `since = "TBD"` maps to future deprecation, the version placeholder maps to current rustc version, and parseable versions map to `RustcVersion`. Non-rustc crates get `NonStandard` or `Unspecified` since values.

## Dependencies
The file depends on `rustc_hir::attrs::{DeprecatedSince, Deprecation}`, `RustcVersion`, `VERSION_PLACEHOLDER`, parser prelude types, `parse_version`, and diagnostics for invalid/missing fields and gated suggestions.

## Integration Points
Allowed targets cover most user-visible items, fields, variants, trait/impl items, use items, foreign items, and crates, with an explicit error for where predicates. Later linting and diagnostics consume the structured deprecation data.

## Risks
Behavior differs between staged API and normal crates, so tests must account for feature context. `suggestion` is gated by `deprecated_suggestion`; using it without the feature emits an error but parsing continues far enough to collect it. The helper expects string-literal-like identifiers through `value_as_ident`, so diagnostic wording depends on parser representation.

## Test/Build Signals
Tests should cover all accepted forms, duplicate keys, unknown keys with and without `deprecated_suggestion`, missing `since`/`note` in staged API mode, invalid versions, `TBD`, version placeholder, name-value shorthand, and target validation including where predicates.
