# Research: sources/rust/library/proc_macro/src/lib.rs

## Purpose
This file is the public surface of Rust's `proc_macro` crate. It defines the token, span, diagnostic, and literal APIs consumed by procedural macro crates, while delegating compiler-specific operations through `bridge::client::Methods`.

## Important APIs/Data Structures
Key public types are `TokenStream`, `TokenTree`, `Group`, `Punct`, `Ident`, `Literal`, `Span`, `Delimiter`, `Spacing`, `LexError`, `ExpandError`, and `ConversionErrorKind`. `TokenStream` stores `Option<bridge::client::TokenStream>` so an empty stream can avoid bridge allocation. `ConcatTreesHelper` and `ConcatStreamsHelper` batch bridge conversions for `FromIterator` and `Extend`. `Literal` exposes constructors for integer, float, string, byte, char, and C string tokens, plus unstable value-extraction APIs.

## Control Flow
Parsing starts at `TokenStream::from_str` or `Literal::from_str`, both forwarding to bridge methods and wrapping compiler error strings in `LexError`. Token construction flows through local Rust wrappers into bridge structs, then back through `token_stream::IntoIter`. Span accessors call bridge span queries. Literal display builds string fragments based on `bridge::LitKind`; value access unescapes via `rustc_literal_escaper`.

## Dependencies
The module depends on sibling modules `bridge`, `diagnostic`, `escape`, and `to_tokens`, plus `rustc_literal_escaper`, `core`, and `std` types such as `CStr`, `PathBuf`, and formatting/error traits.

## Integration Points
This is the proc-macro ABI facade between macro crates and rustc. It re-exports diagnostics and `ToTokens`, exposes the compiler built-in `quote!`, tracks proc-macro environment/path dependencies through `tracked`, and marks many items with stability attributes and diagnostic items.

## Risks
Most operations panic or are unavailable outside a proc-macro bridge context. `!Send`/`!Sync` is intentional and must be preserved. Literal parsing/display has known round-trip caveats for negative numbers, invisible delimiters, and float formatting. Span source text/local paths must not leak into generated code.

## Test/Build Signals
The crate uses strict linting (`missing_docs`, `unsafe_op_in_unsafe_fn`, rustdoc warnings) and rustdoc test attributes. Behavior is largely validated by standard library/proc-macro test suites outside this file; local signals are stability annotations, bridge API use, and compile-time feature gates.
