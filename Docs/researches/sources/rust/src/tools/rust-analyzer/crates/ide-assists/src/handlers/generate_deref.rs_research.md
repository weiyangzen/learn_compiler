# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/generate_deref.rs

## Purpose

This handler implements the `generate_deref` assist for rust-analyzer. It generates either a `core::ops::Deref` implementation or, when `Deref` is already implemented, a `core::ops::DerefMut` implementation for a struct field selected by the user. It supports named record fields and tuple fields.

## Important APIs and Data Structures

- `generate_deref` is the public assist entry point. It delegates to `generate_record_deref` and then `generate_tuple_deref`.
- `generate_record_deref` works from `ast::Struct` plus `ast::RecordField`.
- `generate_tuple_deref` works from `ast::Struct`, `ast::TupleField`, and `ast::TupleFieldList`, deriving the numeric tuple field index.
- `generate_edit` constructs the actual impl AST and inserts it after the struct.
- `existing_deref_impl` uses HIR type information and `FamousDefs` to detect existing `Deref` and `DerefMut` implementations.
- `DerefType` represents the next trait to generate and resolves it back to a HIR trait via `to_trait`.

## Control Flow

The assist first finds a struct and a field at the cursor. For each supported field style, it checks whether the struct already implements `Deref` or `DerefMut`. If neither exists, it prepares a `Deref` impl. If `Deref` exists but `DerefMut` does not, it prepares a `DerefMut` impl. If both exist, the assist is not applicable.

After choosing the trait, the handler resolves an importable trait path with `module.find_path`, records the target field range, and registers an assist edit. The edit uses the syntax factory to build `type Target = FieldType` plus `fn deref(&self) -> &Self::Target` for `Deref`, or `fn deref_mut(&mut self) -> &mut Self::Target` for `DerefMut`. The generated impl is inserted immediately after the struct with matching indentation.

## Dependencies

This file depends on syntax AST editing APIs, `hir` semantic resolution, `ide_db::famous_defs::FamousDefs`, `RootDatabase`, `FileId`, and the assist infrastructure from `crate::assist_context`. It also relies on `generate_trait_impl_intransitive_with_item` from local assist utilities to construct the impl while preserving the struct's generic shape.

## Integration Points

The handler integrates with rust-analyzer's assist registry through `AssistId::generate("generate_deref")`. It uses `AssistContext` for syntax lookup, semantic lookup, file identity, edition information, path configuration, and target crate information. Generated edits are committed via `SourceChangeBuilder` and `SyntaxEditor`.

## Risks

The implementation assumes `impls_trait` can reliably distinguish the existing `Deref`/`DerefMut` state for the selected struct. If trait resolution is incomplete or minicore/famous definitions are unavailable, the assist may not appear. For tuple structs, the field index is computed from syntax children, so unusual syntax recovery cases could affect the generated field access. For `DerefMut`, the generated implementation refers to `Self::Target` without generating the associated type because `DerefMut` inherits it from `Deref`.

## Test and Build Signals

The embedded tests cover record fields, tuple fields at different indices, generic structs, shorter imported trait paths, generation of `DerefMut` when `Deref` already exists, and non-applicability when both impls exist. The tests use `check_assist` and `check_assist_not_applicable` with minicore entries for `deref` and `deref_mut`.
