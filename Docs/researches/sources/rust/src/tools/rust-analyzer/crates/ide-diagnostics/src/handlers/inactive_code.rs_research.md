# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/inactive_code.rs

## Purpose
This handler reports code disabled by `#[cfg]` or `cfg_attr` as weak, unused inactive code.

## Important APIs/Data Structures
`inactive_code` consumes `hir::InactiveCode` and returns `Option<Diagnostic>`. It uses `cfg::DnfExpr` to compute a human-readable inactive reason and emits `DiagnosticCode::Ra("inactive-code", Severity::WeakWarning)`.

## Control Flow
The handler first suppresses diagnostics from macro files. It asks `DnfExpr::why_inactive` for explanation text, appends it to a base message when present, builds a diagnostic over the semantic display range, marks it stable, and tags it as unused.

## Dependencies
It depends on the `cfg` crate, `stdx::format_to`, crate diagnostic types, HIR inactive-code data, and semantic range mapping.

## Integration Points
This is the user-facing side of cfg evaluation. It depends on project cfg options in `d.opts` and feeds editor presentation through weak warning plus unused styling.

## Risks
The comment notes this perhaps should not be a diagnostic. Macro-origin suppression avoids call-site noise but may hide useful details. Explanation strings depend on DNF simplification and cfg option names.

## Test/Build Signals
Tests cover inactive statements, items, associated items, fields, variants, modules, crate roots, `cfg_attr`, true/false cfgs, and disabled `unlinked-file` interactions.
