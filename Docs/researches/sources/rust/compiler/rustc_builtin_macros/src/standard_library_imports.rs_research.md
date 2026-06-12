# Research: sources/rust/compiler/rustc_builtin_macros/src/standard_library_imports.rs

## Purpose
This file injects implicit standard-library or core prelude imports into crate ASTs. It handles `no_core`, `no_std`, and edition-specific prelude paths before name resolution proceeds.

## Important APIs/data structures
The exported function is `inject`, returning the number of inserted items. It builds an `extern crate std/core` item and a `#[prelude_import] use ...::*` item using `ExtCtxt` constructors. Edition selection maps to `rust_2015`, `rust_2018`, `rust_2021`, `rust_2024`, or `rust_future` prelude modules.

## Control flow
`inject` records the original item count, determines whether to inject nothing, `core`, or `std` from pre-configured crate attributes, creates an AST-pass expansion span, chooses call-site hygiene for 2015 extern-crate compatibility and def-site hygiene for newer editions, constructs the edition-specific glob import path, and splices both generated items at the start of the crate.

## Dependencies
The module depends on `rustc_ast`, crate attributes, `rustc_expand::base::ExtCtxt`, `ResolverExpand` for AST pass expansion IDs, `rustc_feature::Features`, session edition information, and span hygiene `AstPass::StdImports`.

## Integration points
This is called by the compiler during crate setup, not as a normal macro. The generated prelude import affects name resolution for almost every Rust crate. It also integrates with `#![no_std]` and `#![no_core]` semantics.

## Risks
Edition-specific hygiene and path roots are delicate. Edition 2015 uses a rooted path and call-site extern-crate ident handling, while later editions use def-site behavior. Incorrect insertion order or attribute tagging could break prelude resolution globally.

## Test/build signals
Rustc bootstrap and edition UI tests are the main validation. Tests should cover `no_core`, `no_std`, all supported editions, prelude import marking, and implicit name availability.
