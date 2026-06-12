# Research: sources/rust/compiler/rustc_attr_parsing/src/validate_attr.rs

## Purpose
This file performs post-expansion meta-syntax validation for attributes that are not handled by the new parsed-attribute system, especially remaining built-in lint attributes and generic key-value attributes.

## Important APIs/Data Structures
- `check_attr(&ParseSess, &Attribute)` is the top-level validation entry point.
- `parse_meta` converts an AST `Attribute` into an AST `MetaItem` while checking delimiters and literal values.
- `check_builtin_meta_item` validates a parsed meta item against an `AttributeTemplate`.
- `emit_malformed_attribute` emits either a lint or hard error with template-derived suggestions.
- `is_attr_template_compatible` checks word, list, one-of, and string name-value compatibility.

## Control Flow
`check_attr` skips doc comments and early trace attributes, then looks up built-in attribute metadata. If the attribute is already parsed by `rustc_attr_parsing`, it returns. Otherwise it parses meta syntax, validates lint attribute shapes against a hardcoded lint template, or checks all key-value attributes for literal-only meta syntax. Malformed doc/link/test/bench forms are linted for compatibility; other malformed built-ins become errors.

## Dependencies
The file depends on AST attribute/meta structures, built-in attribute templates from `rustc_feature`, parser utilities from `rustc_parse`, parse-session diagnostics, lint `ILL_FORMED_ATTRIBUTE_INPUT`, and crate diagnostics.

## Integration Points
This is the compatibility layer between older AST meta validation and the newer semantic parser. It calls `AttributeParser::is_parsed_attribute` to avoid double-validating attributes now handled by parser modules.

## Risks
The file intentionally duplicates/migrates older validation, so drift with new parser behavior is possible. The lint attribute template is hardcoded because lint attributes remain unparsed here. `parse_meta` allows error literals after reporting literal errors, so downstream validation must tolerate `LitKind::Err`.

## Test/Build Signals
UI tests should verify malformed lint attributes, wrong delimiters, suffixed literals, non-literal key-value attributes, malformed built-ins that warn for compatibility, and attributes excluded because they are handled by the new parser.
