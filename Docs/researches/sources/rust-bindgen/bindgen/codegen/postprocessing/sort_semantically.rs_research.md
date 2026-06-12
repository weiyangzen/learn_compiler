# Research: sources/rust-bindgen/bindgen/codegen/postprocessing/sort_semantically.rs

## Purpose

This postprocessing pass sorts generated Rust items into a stable semantic category order. It is intended to make generated bindings more organized after all items have been emitted.

## Important APIs and Data Structures

- `pub(super) fn sort_semantically(file: &mut File)` is the pass entry point.
- `struct Visitor` implements `syn::visit_mut::VisitMut`.
- `visit_items(items: &mut [Item])` sorts a slice of `syn::Item` values by category.
- Sort order gives priority to type aliases, structs, consts, functions, enums, unions, statics, traits, impls, modules, uses, verbatim items, extern crates, foreign mods, and macros.

## Control Flow

`sort_semantically` applies `Visitor` to the whole file. The visitor sorts top-level file items and inline module contents. After sorting a level, it calls the default visitor traversal so nested modules are also processed.

The key function is `items.sort_by_key`, which maps each `syn::Item` variant to a numeric category. Unrecognized variants fall into a late default category.

## Dependencies

The file depends on `syn` AST item variants and `VisitMut`. It is invoked from `postprocessing/mod.rs` when `BindgenOptions::sort_semantically` is enabled.

## Integration Points

The pass runs after `merge_extern_blocks` in the parent `PASSES` list. It works on parsed `syn::File` output from generated tokens and therefore affects the final token order returned by `codegen`.

## Risks

- This pass can reorder items in ways that change readability and snapshot output. It assumes generated Rust items do not depend on textual order beyond Rust's normal item resolution rules.
- `sort_by_key` is stable in Rust's standard library, so relative order within a category is preserved; changing this to an unstable sort would increase diff churn.
- Foreign modules are sorted late, which can visibly move extern declarations away from related type aliases or constants.
- New `syn::Item` variants default to category `18` until explicitly categorized.

## Test/Build Signals

There are no local tests in this file. Useful signals are generated binding snapshot diffs, successful compilation after sorting, and tests that enable `sort_semantically` on bindings containing nested modules and mixed item kinds.
