# Research: sources/rustfmt/config_proc_macro/src/item_struct.rs

## Purpose
Placeholder for future `#[config_type]` support on structs.

## Important APIs/data structures
Exports `define_config_type_on_struct(_st: &syn::ItemStruct) -> syn::Result<TokenStream>`.

## Control flow
The function immediately calls `unimplemented!()`.

## Dependencies
Depends on `proc_macro2::TokenStream` and `syn::ItemStruct`.

## Integration points
Called by `config_type.rs` if the proc macro is applied to a struct.

## Risks
Any struct use of `#[config_type]` will panic during macro expansion. There is no compile-error fallback or test documenting the unsupported behavior.

## Test/build signals
No tests cover this path. Existing smoke coverage only uses enums.
