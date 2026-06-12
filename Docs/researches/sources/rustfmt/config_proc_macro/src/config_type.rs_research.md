# Research: sources/rustfmt/config_proc_macro/src/config_type.rs

## Purpose
Dispatches `#[config_type]` macro expansion based on whether the annotated item is a struct or enum.

## Important APIs/data structures
Exports `define_config_type(input: &syn::Item) -> TokenStream`. It delegates to `define_config_type_on_enum` or `define_config_type_on_struct`.

## Control flow
The function matches `syn::Item::Struct` and `syn::Item::Enum`; any other item panics. The delegated `syn::Result` is immediately unwrapped.

## Dependencies
Depends on `proc_macro2::TokenStream`, `syn`, `item_enum`, and `item_struct`.

## Integration points
Called by `src/lib.rs` from the `config_type` proc macro entry point.

## Risks
Struct support delegates to an unimplemented function, and errors are unwrapped rather than converted into `compile_error!` tokens. Incorrect annotation targets therefore produce panics instead of polished diagnostics.

## Test/build signals
The smoke test covers enum input only. There is no struct or invalid-item test coverage in this file set.
