# Research: sources/rust/compiler/rustc_errors/src/lints.rs

## Purpose
This file defines a small diagnostic type for duplicate unused attributes. It is a lint-oriented structured diagnostic using derive macro metadata.

## Important APIs and data structures
`UnusedDuplicate` derives `Diagnostic` and has three fields: `this: Span` for a machine-applicable removal suggestion, `other: Span` for a note pointing to the earlier attribute, and `warning: bool` controlling a warning submessage about future hard-error behavior.

## Control flow
The `#[derive(Diagnostic)]` macro reads the `#[diag]`, `#[suggestion]`, `#[note]`, and `#[warning]` attributes and generates an implementation that builds a diagnostic with the primary "unused attribute" message, an empty-code removal suggestion at `this`, a note at `other`, and a conditional warning controlled by the boolean field.

## Dependencies
The file depends on `rustc_macros::Diagnostic` and `rustc_span::Span`. At expansion time it integrates with the diagnostic traits and suggestion APIs defined elsewhere in `rustc_errors`.

## Integration points
Callers in lint or attribute-processing code can emit `UnusedDuplicate` through `DiagCtxtHandle::emit_*` or create it through the structured diagnostic API. The machine-applicable suggestion is intended for tooling such as rustfix.

## Risks
The suggestion uses an empty replacement, so the span must exactly cover removable source. If the span is too broad or too narrow, rustfix could delete the wrong text. The future-hard-error warning is controlled by a boolean field, so callers must set it consistently with lint policy.

## Test/build signals
No local tests exist. Build-time derive expansion validates the diagnostic attribute syntax. Behavioral signal comes from lint UI tests and rustfix tests that exercise duplicate attribute removal.
