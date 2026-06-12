# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/convert_tuple_struct_to_named_struct.rs

## Purpose
Implements `convert_tuple_struct_to_named_struct`, converting tuple structs and tuple enum variants into record-style forms with generated field names, and updating constructors, patterns, and positional field accesses.

## Important APIs/Data Structures
The handler works over either `ast::Struct` or `ast::Variant`. It uses generated `ast::Name` values from `generate_names`, then calls `edit_field_references`, `edit_struct_references`, and `edit_struct_def`. Reference processing relies on `NameRefClass` to ensure a call expression is actually a tuple-struct constructor or `Self` constructor. Pattern conversion uses `generate_record_pat_list` to map tuple positions to record fields while preserving rest patterns.

## Control Flow
The assist triggers before the tuple field list and rejects record/unit forms. It generates names `field1`, `field2`, and so on. Field references such as `.0` are replaced with generated names. Constructor calls are rewritten from `T(a, b)` to `T { field1: a, field2: b }`, and tuple-struct patterns become record patterns. The definition field list is replaced with a record field list, preserving field visibility, attributes, where clauses, and struct semicolon removal.

## Dependencies
The handler depends on semantic definitions and usage search from `ide_db`, `NameRefClass` for constructor classification, syntax original ranges for macro-aware edits, `cover_edit_range`, `match_ast!`, and syntax factory/editor APIs. HIR types include `hir::Struct`, `hir::EnumVariant`, and `hir::Adt`.

## Integration Points
The assist is registered as `AssistId::refactor_rewrite("convert_tuple_struct_to_named_struct")`. It integrates with field definitions for positional field access rewrites and with struct/variant definition searches for constructor and pattern rewrites. It may edit current and referenced files.

## Risks
Generated field names are mechanical and may not be semantically meaningful or collision-free. Constructor rewriting must avoid unrelated method calls with similar syntax. Macro-origin ranges and wrapped references require careful original-range mapping. Rest patterns need positional accounting to preserve before-rest and after-rest bindings.

## Test/Build Signals
Tests cover rejection of non-tuple structs, macro arguments, simple structs, cursor positions, visibility, `Self` constructors, destructuring, rest patterns, nested tuple structs, where clauses, enum variants, attributes, field access rewrites, and wrapped references.
