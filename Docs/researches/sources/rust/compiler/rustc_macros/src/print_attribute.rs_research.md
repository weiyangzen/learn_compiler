# Research: sources/rust/compiler/rustc_macros/src/print_attribute.rs

## Purpose

This proc-macro helper generates `PrintAttribute` implementations for structs and enums used by rustc attribute pretty-printing. It maps Rust data shapes to calls on `rustc_ast_pretty::pp::Printer`, omitting fields whose derived `should_render` returns false.

## Important APIs/data structures

`print_attribute(input: Structure<'_>)` is the exported derive generator. `print_fields` converts `syn::Fields` into a destructuring pattern and printing body. It supports named, unnamed, and unit fields, and reports a compile-time error for unions via `quote_spanned!`.

The generated impl targets `PrintAttribute` with `should_render` and `print_attribute`.

## Control flow

The derive inspects `input.ast().data`. Enums produce one match arm per variant and delegate variant field handling to `print_fields`. Structs destructure `self` once and emit the field printing sequence. Named fields print `Variant { field: value }` style content only when at least one field renders; tuple fields print with parentheses under the same render check; unit fields print only the type or variant name.

## Dependencies

The implementation depends on `syn`, `synstructure`, `quote`, and `proc_macro2`. Runtime generated code depends on `rustc_ast_pretty::pp::Printer` and a local `PrintAttribute` trait in the derive expansion target.

## Integration points

This file is wired from `rustc_macros` derive dispatch and is consumed by AST/attribute data types that need stable pretty-printing. Its generated code relies on nested fields also implementing `PrintAttribute`.

## Risks

The macro assumes named fields always have identifiers and does not validate malformed field attributes because it has none of its own. Formatting changes here affect user-visible pretty-printed attributes. Empty named or tuple variants return after printing the variant name because all fields are considered non-rendering.

## Test/build signals

Build coverage comes from crates deriving `PrintAttribute`. Useful checks are `cargo check -p rustc_macros` and downstream UI/pretty-printer tests that compare rendered attribute output.
