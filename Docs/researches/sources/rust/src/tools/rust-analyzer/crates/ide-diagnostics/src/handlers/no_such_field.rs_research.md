# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/no_such_field.rs

## Purpose
This handler reports invalid fields in record expressions or patterns and also handles the private-field variant of the same HIR diagnostic. For record expression fields, it can offer a fix that creates the missing field in the struct, union, or enum variant definition.

## Important APIs/data structures
The entry point consumes `hir::NoSuchField` and inspects `VariantId` plus `d.private` to choose rustc codes `E0451`, `E0559`, or `E0560`. Fixes use `Semantics`, `HasSource`, `HirDisplay`, `EditionedFileId`, `TextEdit`, `SourceChange`, and syntax constructors in `syntax::ast::make`. It also delegates private-field fixes to `handlers::private_field::field_is_private_fixes`.

## Control flow
`no_such_field` chooses the diagnostic code/message and points at `d.field`. `fixes` parses the field syntax and only proceeds for record expression fields. If the field is private, it asks the private-field handler to make visibility fixes. Otherwise `missing_record_expr_field_fixes` resolves the surrounding record literal to a variant, locates its field list, infers the type of the supplied expression, renders that type in the definition module, and inserts a new field while preserving indentation and comma placement.

## Dependencies
The handler depends on HIR resolution of variants, semantic type inference for the invalid field expression, source mapping back to original files, and syntax editing helpers for record fields. It uses `either::Either` because `hir::NoSuchField.field` can map to different syntax node shapes.

## Integration points
It integrates with the private-field handler for visibility changes and with the IDE source-change system for edits in a definition file that may differ from the usage file. When adding fields from another file, it prefixes `pub(crate)` for structs/unions but not enum variants.

## Risks
Fixes are intentionally absent for pattern fields. Type inference failures suppress creation fixes. Macro sources, cfg-disabled fields, tuple fields, and cross-module visibility are sensitive; the file has FIXME notes for macro support and checking submodules more precisely than `FileId`.

## Test/build signals
Tests use `check_diagnostics`, `check_fix`, and `check_no_fix`. They cover disabled cfg fields, missing struct/enum fields, empty field lists, external-crate edits, private fields, macro-created types, pattern non-fixes, and formatting of inserted record fields.
