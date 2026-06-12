# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/generate_mut_trait_impl.rs

## Purpose

This handler implements `generate_mut_trait_impl`, which derives a mutable counterpart impl from an existing immutable trait impl. Supported conversions include `Index` to `IndexMut`, `AsRef` to `AsMut`, `Borrow` to `BorrowMut`, and `Deref` to `DerefMut`.

## Important APIs and Data Structures

- `generate_mut_trait_impl` is the assist entry point.
- `get_trait_mut` maps resolved famous immutable traits to mutable trait names.
- `apply_generate_mut_impl` transforms a cloned impl syntax tree.
- `process_method_name` maps method names such as `index` to `index_mut`.
- `process_ret_type` changes `&T` return types into `&mut T`.
- `process_ref_mut` mutates a tail reference expression from `&expr` to `&mut expr`.
- `delete_with_trivia` removes associated type aliases and adjacent trivia from the generated mutable impl.

## Control Flow

The assist finds an impl at the cursor, resolves its trait path, and checks whether it is one of the known immutable traits through `FamousDefs` and `resolve_target_trait`. It clones the impl with reset indentation into a temporary syntax editor, rewrites the trait name, rewrites the first recognized method name, deletes the first associated type alias, changes `self` to `&mut self`, changes reference return types to mutable references, and adjusts a tail `&expr` body to `&mut expr` when possible. The transformed impl is inserted before the original impl with matching indentation and optional snippet annotation.

## Dependencies

The file depends on `ide_db::famous_defs::FamousDefs`, `ide_db::traits::resolve_target_trait`, syntax editing primitives, and assist infrastructure. It relies on famous definitions for the supported standard traits.

## Integration Points

The assist registers as `generate_mut_trait_impl` and targets the original impl range. It is designed to integrate with standard trait impl workflows by leaving the original immutable impl untouched and inserting the mutable impl immediately before it.

## Risks

The transformation is syntactic after the initial trait resolution. It rewrites only the first matching method name and first associated type alias, so unusual impls with multiple methods or aliases may need manual cleanup. The file comment notes that generating a correct `index_mut` body from `index` is not always possible; the assist produces a best-effort mutable body that users may need to edit. It does not generate anything for locally defined traits with the same names because it requires famous trait resolution.

## Test and Build Signals

Tests cover `Index` to `IndexMut`, `AsRef` to `AsMut`, `Deref` to `DerefMut`, where clauses, nested indentation, non-applicability for non-famous local traits, and no-snippet behavior.
