# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/nameres/diagnostics.rs

## Purpose

`nameres/diagnostics.rs` defines the diagnostic payloads emitted while constructing `DefMap` and associated item collections. It is a typed transport layer between name-resolution/macro-collection code and later diagnostic rendering.

## Important APIs and Data Structures

- `DefDiagnosticKind` enumerates unresolved modules, unresolved extern crates, unresolved imports, unconfigured code, unresolved macro calls, unimplemented builtin macros, invalid derive targets, malformed derives, macro definition errors, and macro expansion errors.
- `DefDiagnostics` stores zero or more diagnostics in an optional `ThinArc` and exposes `iter`.
- `DefDiagnostic` pairs a `ModuleId` with a `DefDiagnosticKind`.
- Constructor helpers include `unresolved_module`, `unresolved_extern_crate`, `unresolved_import`, `macro_error`, `unconfigured_code`, `unresolved_macro_call`, `unimplemented_builtin_macro`, `invalid_derive_target`, and `malformed_derive`.

## Control Flow

Collector code creates `DefDiagnostic` values at the site where resolution or expansion fails and appends them to the active def map or returns them from associated-item queries. `DefDiagnostics::new` compresses empty diagnostic lists to `None` and stores non-empty lists in a `ThinArc` for cheap cloning and iteration.

## Dependencies

The file depends on `cfg::CfgExpr` and `CfgOptions`, `hir_expand` macro call kinds and expansion error kinds, attribute ids, `ModPath`, use-tree indices, syntax AST marker types, `AstId`, and `ModuleId`.

## Integration Points

`collector.rs`, `assoc.rs`, and other name-resolution code use these constructors to report errors. Downstream diagnostic layers inspect `DefDiagnosticKind` to produce user-facing messages and source ranges based on the stored AST ids and module context.

## Risks

Adding a diagnostic kind requires downstream rendering support or the diagnostic can be silently ignored. Constructors are visibility-scoped as `pub(super)` or `pub(crate)` to keep emission centralized; widening them may encourage inconsistent diagnostic creation. `DefDiagnostics` optimizes empty lists, so callers should use `iter` rather than assuming an internal vector exists.

## Test and Build Signals

Signals include tests for unresolved imports/modules, unresolved extern crates, cfg-disabled code, invalid derives, malformed derives, unresolved macro calls, and proc macro expansion errors. Build failures may appear when adding enum variants without updating downstream matches.
