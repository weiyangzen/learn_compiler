# Research: sources/rust/src/tools/rustfmt/config_proc_macro/src/config_type.rs

## Purpose
This module dispatches `#[config_type]` expansion based on whether the annotated item is a struct or enum.

## Important APIs/Data Structures
The main function is `define_config_type(input: &syn::Item) -> TokenStream`. It delegates to `define_config_type_on_struct` or `define_config_type_on_enum`.

## Control Flow
The function pattern matches `syn::Item`. Structs and enums are forwarded to specialized modules and unwrapped. Other item kinds panic with `Expected enum or struct`.

## Dependencies
It depends on `proc_macro2::TokenStream`, `syn::Item`, and sibling modules `item_enum` and `item_struct`.

## Integration Points
`src/lib.rs` calls this module from the `config_type` procedural macro entrypoint after parsing the input token stream.

## Risks
The struct branch currently reaches an unimplemented function, so annotating a struct will compile the macro crate but panic during expansion. The unconditional `.unwrap()` converts generation errors into proc-macro panics rather than structured diagnostics.

## Test/Build Signals
The smoke test covers enum input. There is no positive test for struct support because it is not implemented.
