# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/unresolved_module.rs

## Purpose
This handler reports `mod foo;` declarations whose module file cannot be found and offers file-creation fixes for candidate module paths.

## Important APIs/data structures
It consumes `hir::UnresolvedModule`, uses `AnchoredPathBuf`, `FileSystemEdit::CreateFile`, `Assist`, `itertools::Itertools`, `ExpandDatabase`, and the shared `fix` helper. The diagnostic code is rustc hard error `E0583`.

## Control flow
The entry point formats a message based on zero, one, or many candidate paths and reports at `d.decl`. `fixes` resolves the module declaration syntax and maps every candidate to a `CreateFile` source change anchored at the original module file.

## Dependencies
The handler depends on upstream module-resolution candidate generation and original-file mapping from the module declaration.

## Integration points
It integrates with IDE file-system edits, not just text edits, so applying a fix creates `foo.rs` or `foo/mod.rs` with empty contents.

## Risks
Candidate paths must be correct relative to the anchor file. The generated file is empty, so users still need to add content. There is no guard in the handler against candidate list emptiness; it simply creates an empty fix vector when candidates are empty.

## Test/build signals
Tests verify diagnostics for nested module declarations and candidate message formatting for `foo.rs`/`foo/mod.rs`.
