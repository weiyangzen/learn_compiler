# Research: sources/rust/src/librustdoc/passes/lint/redundant_explicit_links.rs

## Purpose
This lint finds intra-doc links whose explicit destination is redundant because the displayed label resolves to the same target. It suggests simplifying `[Type](Type)` or reference-style equivalents to `[Type]`.

## Important APIs/Data Structures
`LinkData` stores the display text, a resolvable label, and the label's markdown range. `visit_item` prepares doc hunks with `prepare_to_doc_link_resolution`. The main checks are `check_redundant_explicit_link`, `check_inline_or_reference_unknown_redundancy`, and `check_reference_redundancy`.

## Control Flow
For each doc hunk, the pass filters hidden/private items when those are not documented, finds the nearest module's `DocLinkResMap`, and parses links with pulldown-cmark. `collect_link_data` consumes events inside a link and only accepts plain text or inline code labels. The checker compares destination and display resolutions across type, value, and macro namespaces. If equal, it maps display, explicit target, and full link ranges back to source spans and emits `REDUNDANT_EXPLICIT_LINKS`.

## Dependencies
The file depends on rustdoc link resolution maps, pulldown-cmark link events, HIR `DefKind`/`Res`, doc-hidden/effective-visibility helpers, and rustc diagnostic APIs.

## Integration Points
It runs after intra-doc link resolution data is available. It avoids macro-expanded spans for machine-facing suggestions and handles inline, unknown-reference, and full reference links separately.

## Risks
Range extraction for nested brackets/parentheses and reference definitions is delicate. The unsafe pointer offset in `offset_reference_def_range` relies on borrowed markdown slices actually pointing into the original document. Display text with markup is deliberately skipped.

## Test/Build Signals
No local unit tests are present. Expected coverage is rustdoc UI tests around redundant explicit links, plus compiler build coverage for the range and diagnostic code.
