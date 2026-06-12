# Research: sources/rust/library/proc_macro/src/to_tokens.rs

## Purpose
This file defines the unstable `ToTokens` trait used by `proc_macro::quote!` interpolation and by consumers that want a common conversion path into `TokenStream`.

## Important APIs/Data Structures
`ToTokens` requires `to_tokens(&self, &mut TokenStream)` and provides default `to_token_stream` and `into_token_stream` helpers. Implementations cover core proc-macro token types, references, `Box`, `Rc`, `Cow`, `Option`, numeric primitives, `bool`, `char`, `str`, `String`, `CStr`, and `CString`.

## Control Flow
Most implementations append one token or delegate to an inner `ToTokens` value. `TokenTree::into_token_stream` uses `ConcatTreesHelper` for an efficient single-token stream, while `TokenStream::into_token_stream` returns itself. Primitive implementations construct appropriate `Literal` values, except `bool`, which emits an `Ident` named `true` or `false`.

## Dependencies
The file depends on `std::borrow::Cow`, `std::ffi::{CStr, CString}`, `std::rc::Rc`, and proc-macro types from the crate root including `ConcatTreesHelper`, `Literal`, `Ident`, `Span`, and token wrappers.

## Integration Points
`lib.rs` re-exports `ToTokens` behind `proc_macro_totokens`. `quote.rs` relies on this trait for both ordinary token construction and interpolation. External procedural macro authors can implement it for their own AST-like types.

## Risks
The trait is unstable, so API shape and supported blanket implementations can change. Numeric conversions always create suffixed literals, which may be surprising if callers expect inference. Float conversions can panic through the `Literal` constructors for non-finite values.

## Test/Build Signals
The included documentation example is a rustdoc test under the crate's doctest settings. Broader validation comes from compiling `quote!` expansions and proc-macro tests that interpolate all supported primitive and wrapper types.
