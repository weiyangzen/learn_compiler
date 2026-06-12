# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/cfi_encoding.rs

## Purpose
This file parses the `cfi_encoding` attribute, which supplies a non-empty string encoding for CFI-related type metadata.

## Important APIs and Data Structures
`CfiEncodingParser` implements `SingleAttributeParser` for `sym::cfi_encoding`. It produces `AttributeKind::CfiEncoding { encoding }`.

## Control Flow
`convert` requires name-value syntax, requires the value to be a string literal, trims it to reject empty or whitespace-only encodings, and returns the structured attribute kind.

## Dependencies
The parser uses the attribute prelude for parser traits, symbols, templates, `AcceptContext`, target allow-listing, and `AttributeKind`.

## Integration Points
Allowed targets are structs, foreign types, enums, and unions, with warnings for other targets. Later CFI/type metadata code consumes the encoding string.

## Risks
Validation here only checks non-emptiness, not encoding grammar. Downstream consumers must reject semantically invalid encodings if more structure is required. Target warnings may allow malformed use to proceed farther than expected.

## Test/Build Signals
Tests should cover valid string values, empty and whitespace-only strings, non-string values, non-name-value forms, and target diagnostics for allowed and warned targets.
