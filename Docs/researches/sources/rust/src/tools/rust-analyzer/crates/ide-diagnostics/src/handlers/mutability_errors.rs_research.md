# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/mutability_errors.rs

## Purpose
This handler translates HIR mutability diagnostics into IDE diagnostics for two cases: attempts to mutate immutable locals (`need_mut`) and bindings marked `mut` but never mutated (`unused_mut`). It also builds quick fixes that insert `mut` at all source occurrences of a local or remove redundant `mut` tokens.

## Important APIs/data structures
The main inputs are `hir::NeedMut`, `hir::UnusedMut`, `DiagnosticsContext`, and HIR local source lookups such as `d.local.sources`, `primary_source`, `name`, and `is_ref`. Output uses `Diagnostic::new_with_syntax_node_ptr`, `DiagnosticCode::RustcHardError("E0384")`, `DiagnosticCode::RustcLint("unused_mut")`, `TextEdit`, `SourceChange`, and the shared `fix` helper. The local `token` helper finds a token of a requested `SyntaxKind` among direct children.

## Control flow
`need_mut` parses or expands the diagnostic span, optionally widens assignment diagnostics from the variable to the whole binary assignment expression, rejects simple fixes for `ref` locals, and inserts `mut ` before each source name for the local. `unused_mut` obtains the primary local syntax, iterates all local sources, deletes each `mut` token plus following whitespace, and attaches the resulting fix. Both handlers map syntax pointers back through the diagnostics context before constructing the final diagnostic.

## Dependencies
The file depends on HIR expansion support (`ExpandDatabase`), rust-analyzer syntax AST/token APIs, `ide_db` text edits and source changes, and crate-level diagnostic/fix constructors. Its fix logic relies on HIR retaining every syntactic source for a local, including pattern occurrences.

## Integration points
These functions are called from the ide-diagnostics dispatch for HIR mutability diagnostics. The reports they emit integrate with rustc-compatible codes and the IDE quick-fix pipeline. `token` is `pub(super)`, so sibling handlers can reuse direct-token lookup if needed.

## Risks
Macro-expanded sources are explicitly noted as weak spots, and `unused_mut` is not marked stable because `#[allow(unused_mut)]` in proc macros can produce false positives. The `need_mut` code deliberately avoids `ref`/`ref mut` cases because adding `mut` there is not a simple local edit. Assignment-span widening must avoid destructuring assignments, so AST-parent assumptions are important.

## Test/build signals
The local test module uses `check_diagnostics`, `check_diagnostics_with_disabled`, and `check_fix`. Coverage includes simple unused mut, false positives, mutable references, patterns, arrays, indexing, deref, closure traits, raw pointers, disabled diagnostics, and quick-fix output.
