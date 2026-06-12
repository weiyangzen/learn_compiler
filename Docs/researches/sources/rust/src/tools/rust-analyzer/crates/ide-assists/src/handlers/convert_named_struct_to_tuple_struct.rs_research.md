# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/convert_named_struct_to_tuple_struct.rs

## Purpose
Implements `convert_named_struct_to_tuple_struct`, converting record structs and record enum variants into tuple forms. It also updates constructor expressions, destructuring patterns, and field accesses across usage sites.

## Important APIs/Data Structures
The handler works over either `ast::Struct` or `ast::Variant` via `either::Either`. It resolves the HIR definition with `ctx.sema.to_def`, searches usages through `ide_db::defs::Definition`, and edits source with `SourceChangeBuilder` and `SyntaxEditor`. Key helpers are `edit_struct_def`, `edit_struct_references`, `process_struct_name_reference`, `record_to_tuple_struct_like`, `edit_field_references`, `delete_whitespace`, and `remove_trailing_comma`.

## Control Flow
The assist triggers before the record field list starts and rejects tuple/unit forms. On application, it first rewrites field references like `.x` to positional fields like `.0`. It then finds struct or variant usages, identifies record expressions and record patterns whose path resolves to the converted item, changes braces to parentheses, and removes field names and colons from field entries. Finally, it rewrites the definition field list from `{ name: Ty }` to `(Ty)` while preserving field visibility, attributes, and where-clause placement.

## Dependencies
The file depends on `ide_db` usage search, semantic original-range mapping for macro-aware edits, `syntax::algo::next_non_trivia_token`, `match_ast!`, and `utils::cover_edit_range`. HIR dependencies include `hir::Struct`, `hir::EnumVariant`, `hir::Adt`, and fields reached through definitions.

## Integration Points
The assist is registered as `AssistId::refactor_rewrite("convert_named_struct_to_tuple_struct")`. It may edit the current file and other files containing references. It integrates with the search subsystem by converting the selected AST node into a semantic definition and with the syntax editor by using original source ranges for references.

## Risks
The code comments identify incomplete handling for unordered record fields and insertion of rest patterns. The definition edit currently avoids structs defined inside macros. Usage rewriting relies on the referenced path being the last path segment and on original-range recovery. Multi-file edits can overlap if constructor and field-reference edits touch nearby tokens, so range selection through `cover_edit_range` is important.

## Test/Build Signals
Tests cover non-applicable tuple and unit structs, simple conversions, cursor positions on `struct` and visibility, `Self` constructors, record patterns, rest patterns, visibility, nested references, where clauses, enum variants, macros at usage sites, attributes, and field access rewrites. The test harness verifies exact output for definition and usage edits.
