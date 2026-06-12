# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/incorrect_case.rs

## Purpose
This handler reports Rust naming-convention violations and offers a rename-based fix to convert identifiers to the suggested case.

## Important APIs/Data Structures
`incorrect_case` consumes `hir::IncorrectCase`. It maps `CaseType` to rustc lints: `non_snake_case`, `non_upper_case_globals`, and `non_camel_case_types`. `fixes` uses `NameClass` and `RenameDefinition` to build a lazy assist.

## Control Flow
The handler formats a message from identifier type, current text, expected case, and suggestion. The fix parses or expands the file, classifies the name node, computes the rooted original range, creates an unresolved fix, and resolves a full rename source change only if the assist resolution strategy requests it.

## Dependencies
It depends on HIR case information, `ExpandDatabase`, `ide_db::defs::NameClass`, `ide_db::rename::RenameDefinition`, assist types, syntax AST nodes, and `unresolved_fix`.

## Integration Points
The file connects HIR naming diagnostics to the rename subsystem, so a casing fix updates references rather than just the declaration text.

## Risks
Fix availability depends on successful name classification. Rename resolution can be expensive, hence the lazy unresolved fix pattern. Macro-expanded identifiers and unusual name definitions may fail to produce a source change.

## Test/Build Signals
Tests cover fixes for structs, parameters, functions, locals, modules, and methods; diagnostics for functions, parameters, variables, fields, unions, enums, variants, consts, and statics; and no-diagnostic cases for accepted acronyms or `repr(C)` unions.
