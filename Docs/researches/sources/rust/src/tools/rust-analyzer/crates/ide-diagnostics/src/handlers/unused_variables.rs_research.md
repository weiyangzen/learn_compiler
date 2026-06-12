# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/unused_variables.rs

## Purpose
This handler reports unused local variables and offers a fix that prefixes the binding name with `_` to silence the warning.

## Important APIs/data structures
It consumes `hir::UnusedVariable`, uses HIR local source/name data, `RootDatabase`, `FileRange`, `TextRange`, `Edition`, `AssistId`, `Label`, `SourceChange`, and `TextEdit`.

## Control flow
The entry point skips macro-file sources, computes the diagnostic range, finds the original name range contained within that diagnostic range, detects shorthand record pattern fields, and emits `DiagnosticCode::RustcLint("unused_variables")`. `fixes` strips raw identifier `r#` for display, builds either `_name` or `name: _name` for shorthand fields, and replaces only the name range.

## Dependencies
The handler depends on HIR local source mapping, syntax parent checks for `RecordPatField`, edition-aware name display, and original-file ranges.

## Integration points
It emits rustc lint diagnostics and IDE assists. It interacts behaviorally with `unused_mut`: tests note that an unused variable should not also emit `unused_mut` for the same binding.

## Risks
Macro diagnostics are skipped because allow-handling and edits in expansions are not supported. The parameter name `is_in_marco` is misspelled but local. Shorthand record patterns require a different replacement shape to avoid changing pattern semantics.

## Test/build signals
Tests cover function parameters, lets, tuple and record patterns, shorthand fields, raw identifiers, arrays, macros/no-macro behavior, disabled cases, and fix output for name replacement.
