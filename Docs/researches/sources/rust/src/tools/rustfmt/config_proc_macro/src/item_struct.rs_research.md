# Research: sources/rust/src/tools/rustfmt/config_proc_macro/src/item_struct.rs

## Purpose
This module is the placeholder for generating `#[config_type]` support on structs.

## Important APIs/Data Structures
It exposes `define_config_type_on_struct(_st: &syn::ItemStruct) -> syn::Result<TokenStream>`.

## Control Flow
The function immediately calls `unimplemented!()`. No token generation occurs.

## Dependencies
It depends only on `proc_macro2::TokenStream` and `syn::ItemStruct`.

## Integration Points
`config_type.rs` dispatches struct inputs to this function, and `lib.rs` exposes that path through the `config_type` procedural macro.

## Risks
Applying `#[config_type]` to a struct will panic during macro expansion. The public dispatcher comment already notes this missing implementation, so callers must avoid struct inputs.

## Test/Build Signals
Current tests do not exercise this function. A compile-fail test would be useful if struct support is intentionally unavailable; otherwise implementation tests are needed when the TODO is addressed.
