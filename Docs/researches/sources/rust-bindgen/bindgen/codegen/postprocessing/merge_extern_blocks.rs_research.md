# Research: sources/rust-bindgen/bindgen/codegen/postprocessing/merge_extern_blocks.rs

## Purpose

This postprocessing pass merges multiple `extern` blocks with identical ABI and attributes inside a generated Rust `syn::File`. It reduces repeated foreign modules after codegen has already produced valid Rust tokens.

## Important APIs and Data Structures

- `pub(super) fn merge_extern_blocks(file: &mut File)` is the pass entry point.
- `struct Visitor` implements `syn::visit_mut::VisitMut`.
- `visit_items(items: &mut Vec<Item>)` performs the actual merge.
- The merge operates on `syn::Item::ForeignMod` and stores temporary `ItemForeignMod` values.

## Control Flow

`merge_extern_blocks` runs `Visitor.visit_file_mut(file)`. The visitor calls `visit_items` for top-level file items and for inline module contents. `visit_items` takes the original item vector, moves all non-extern items back immediately, and collects foreign modules separately.

For every `Item::ForeignMod`, it searches the collected extern blocks for one with equal `attrs` and `abi`. If found, it appends the block's foreign items to the existing block. Otherwise, it stores the whole foreign block. After processing all original items, it appends the merged extern blocks to the end of the item list.

## Dependencies

The file depends on `syn` AST types and `VisitMut`: `File`, `Item`, `ItemForeignMod`, and `ItemMod`. It is invoked from `postprocessing/mod.rs` based on the `BindgenOptions::merge_extern_blocks` flag.

## Integration Points

This pass expects codegen output to be parseable as a `syn::File`; parsing is handled by the parent postprocessing module. It integrates with `sort_semantically` through the ordered pass list in `postprocessing/mod.rs`, where merge currently runs before semantic sorting.

## Risks

- Merged extern blocks are appended after non-extern items, so this pass changes item ordering even when only merging is enabled.
- Equality is based only on attributes and ABI. Other fields such as `unsafety` and brace tokens are not part of the match check, so blocks with the same attrs/ABI but different unsafe state could be merged into the first block's metadata.
- `extend_from_slice` clones foreign items, which is fine for syntax trees but may matter for large generated bindings.
- The recursive visitor processes nested modules independently, not across module boundaries.

## Test/Build Signals

There are no local tests in this file. Build-time signal comes from successful parsing in the parent module, successful Rust compilation of postprocessed output, and any generated binding tests that rely on merged extern block syntax.
