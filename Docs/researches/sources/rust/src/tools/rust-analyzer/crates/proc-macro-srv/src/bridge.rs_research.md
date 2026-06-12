# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-srv/src/bridge.rs

## Purpose

Re-exports rustc proc-macro bridge types under crate-local aliases parameterized by this server's token stream implementation.

## Important APIs and Data Structures

Important exports are `DelimSpan`, `Diagnostic`, `ExpnGlobals`, `LitKind`, and aliases for `TokenTree<S>`, `Literal<S>`, `Group<S>`, `Punct<S>`, and `Ident<S>`.

## Control Flow

There is no runtime control flow. The aliases bind `rustc_proc_macro::bridge` generic token types to `crate::token_stream::TokenStream<S>` and `intern::Symbol`.

## Dependencies

Depends on `rustc_proc_macro::bridge`, local token stream types, and `intern::Symbol`.

## Integration Points

Used by server backends, dylib proc-macro invocation, and token parsing/formatting code to avoid repeating long bridge generic types.

## Risks

The aliases are tied to rustc's internal proc-macro bridge shape, so rustc ABI/API changes can require updates throughout the server.

## Test and Build Signals

Build signal is successful compilation with `sysroot-abi`; type mismatches here usually produce widespread server_impl or dylib compile errors.
