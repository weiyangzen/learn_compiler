# Research: sources/rust-bindgen/bindgen/codegen/postprocessing/mod.rs

## Purpose

This module coordinates optional postprocessing passes over generated Rust token streams. It converts a list of emitted item token streams into a `syn::File` only when at least one configured pass requires AST-level mutation.

## Important APIs and Data Structures

- `pub(crate) fn postprocessing(items: Vec<TokenStream>, options: &BindgenOptions) -> TokenStream` is the entry point.
- `struct PostProcessingPass` stores a predicate `should_run` and a `run` function.
- `pass!` builds `PostProcessingPass` entries for option fields that share names with pass functions.
- `PASSES` currently includes `merge_extern_blocks` and `sort_semantically`.

## Control Flow

The function first concatenates all generated item token streams. It checks `PASSES` to see whether any pass is enabled in `BindgenOptions`. If no pass is enabled, it returns the concatenated tokens directly.

If a pass is enabled, it reparses the generated tokens as a `syn::File`, runs each enabled pass in `PASSES` order, and converts the mutated file back into tokens with `ToTokens`.

## Dependencies

The module depends on `proc_macro2::TokenStream`, `quote::ToTokens`, `syn::parse2`, and `syn::File`. It owns the local submodules `merge_extern_blocks` and `sort_semantically`, and it reads boolean flags from `BindgenOptions`.

## Integration Points

The main codegen entry point calls this module after all regular token generation, dynamic-library token insertion, and static wrapper serialization decisions are complete. Since it reparses generated code with `syn`, it is an integration boundary between quote-based generation and AST-based cleanup.

## Risks

- The `parse2::<File>(items).unwrap()` is deliberate but fatal if earlier codegen emits invalid Rust items.
- Postprocessing can change item order and grouping, so downstream snapshot tests may be sensitive to pass order.
- Adding a new pass requires a `BindgenOptions` field with the same name as the pass function if using the `pass!` macro.
- Since all enabled passes operate on one parsed file, syntax not supported by the pinned `syn` version can block postprocessing even if raw tokens would otherwise be accepted by rustc.

## Test/Build Signals

There are no local tests in this file. Signals include successful `syn` parsing, successful compilation of generated bindings after enabled passes, and generated-output tests that cover `merge_extern_blocks` and `sort_semantically` options.
