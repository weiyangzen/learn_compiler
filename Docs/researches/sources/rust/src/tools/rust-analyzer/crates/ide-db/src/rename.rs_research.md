# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/rename.rs

## Purpose
This file implements core rename infrastructure for rust-analyzer. It validates new identifiers, finds references through search, edits definition and reference sites, handles module filesystem moves, and preserves Rust shorthand syntax where possible.

## Important APIs/data structures
`RenameConfig` controls conflict reporting. `RenameError`, `format_err!`, and `bail!` provide local error handling. `RenameDefinition` controls whether the definition itself is edited. `Definition::rename` and `Definition::range_for_rename` are the main public entry points. `IdentifierKind` classifies candidate names as identifiers, lifetimes, underscore, or lowercase `self`.

## Control flow
`Definition::rename` rejects non-local or non-renamable definitions, selects the crate edition, and dispatches modules to `rename_mod` and other definitions to `rename_reference`. Module rename adds file/directory move edits when applicable, edits the module declaration, and edits references. Reference rename validates lifetime versus identifier rules, converts trait items to trait definitions, collects usages, rejects `_` when multiple references exist, builds reference edits, handles field constructor shorthand propagation, and optionally edits the definition. Specialized edit builders split or collapse record expression/pattern shorthand forms.

## Dependencies
The module depends on HIR definitions/source mapping/search, syntax AST nodes, `SourceChange`, `FileSystemEdit`, `TextEditBuilder`, crate editions, `SyntaxContext`, rustc hash sets, and local trait conversion and syntax helper functions.

## Integration points
The IDE rename request, diagnostics that fix incorrect case, and any refactoring feature needing rename edits can use this infrastructure. File-system move edits integrate with the client-side workspace edit layer.

## Risks
Macro-origin names are explicitly difficult; some macro definitions cannot be safely renamed. Field shorthand edits involve overlapping ranges and cancellation. Constructor return analysis is heuristic. Module rename must coordinate source edits and filesystem moves without renaming crate roots.

## Test/build signals
Tests are not local to this file; comments point to IDE rename tests. Coverage markers identify important shorthand/conflict branches. Build signals include successful use of `Definition::rename` across many definition variants.
