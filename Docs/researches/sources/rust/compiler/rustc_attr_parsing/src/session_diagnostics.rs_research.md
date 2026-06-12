# Research: sources/rust/compiler/rustc_attr_parsing/src/session_diagnostics.rs

## Purpose
This file defines diagnostics emitted from attribute parsing that are tied to session-level parsing and validation. It covers stability, repr, doc, link, unsafe attribute, meta-item, and generic malformed attribute errors.

## Important APIs/Data Structures
- Many `Diagnostic` structs encode specific error codes such as `E0537`, `E0542`, `E0552`, `E0589`, `E0693`, and others.
- `AttributeParseErrorReason` enumerates generic malformed-shape reasons used by `context.rs`.
- `AttributeParseError` implements `Diagnostic` manually to render labels, error codes, notes, and suggestions from templates or parser-provided suggestions.
- `ParsedDescription` distinguishes attribute parsing from macro parsing.
- `MetaBadDelim`, `InvalidMetaItem`, and `SuffixedLiteralInAttribute` support low-level meta syntax diagnostics.

## Control Flow
Most structs are passive diagnostic payloads. `AttributeParseError::into_diag` is the main control-heavy path: it creates a generic malformed input diagnostic, switches on the reason, assigns labels and selected error codes, attaches docs from the template, and emits suggestions when the suggestion list is small enough.

## Dependencies
The file depends on rustc diagnostic derive macros, AST literal and attribute types, `AttributeTemplate`, HIR `AttrPath`, target tuple types, spans, symbols, and the local `Suggestion` type from `context.rs`.

## Integration Points
`context.rs` creates `AttributeParseError` for expectation helper failures. `parser.rs` emits `MetaBadDelim`, `InvalidMetaItem`, and `SuffixedLiteralInAttribute`. Individual attribute parsers instantiate the specific diagnostics for repr, stability, doc, link, and target-specific validation.

## Risks
Manual diagnostic rendering centralizes error code assignment; changes can affect many UI tests. Suggestion suppression when four or more suggestions exist is a usability policy that may hide helpful forms for attributes with broad templates. Several diagnostics duplicate older `rustc_passes` behavior, so migrations must keep messages compatible.

## Test/Build Signals
Diagnostic derive compilation is an immediate build signal. UI test baselines are the main correctness signal for malformed attributes, repr formats, stability attributes, unsafe attribute wrapping, meta delimiter/literal errors, and parser suggestion wording.
