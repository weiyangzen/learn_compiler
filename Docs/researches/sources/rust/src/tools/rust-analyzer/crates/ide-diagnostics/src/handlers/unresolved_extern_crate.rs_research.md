# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/unresolved_extern_crate.rs

## Purpose
This handler reports `extern crate` declarations that rust-analyzer cannot resolve.

## Important APIs/data structures
It consumes `hir::UnresolvedExternCrate`, reports at `d.decl`, and emits `DiagnosticCode::RustcHardError("unresolved-extern-crate")`.

## Control flow
The entry point directly creates a stable diagnostic with the message `unresolved extern crate`.

## Dependencies
The handler relies on HIR crate resolution. It has no local source analysis or fixes.

## Integration points
It is part of crate/module resolution diagnostics and can appear with unresolved imports, though tests verify deduplication-related scenarios elsewhere.

## Risks
The code string is not a numbered rustc error. The handler should avoid reporting `extern crate self as ...`, which is covered by tests.

## Test/build signals
Tests cover a missing extern crate with an existing dependency and the accepted `extern crate self as foo` form.
