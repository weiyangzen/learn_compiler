# Research: sources/rust/tests/rustdoc-ui/intra-doc/value-ctor.rs

## Purpose
This source is a intra-doc link resolution test focused on value ctor. The file contains 8 documentation-comment lines, so rustdoc parsing of comments is central to the case. Expected annotations cover ERROR diagnostics rather than normal successful documentation only.
Key local themes: `intra-doc`, `rustdoc`.

## Important APIs and Data Structures
Primary declared Rust items are `enum Foo`, `struct MyStruct`, `enum MyEnum`, `struct Internals`, `mod inside`, `struct Internals2`, `enum Internals2`.
Attributes shape the test surface: `#![deny(rustdoc::broken_intra_doc_links)`, `#![crate_name = "foo"`.
Documented links or markdown references include `[value@Foo::X]`, `[tst][value@MyStruct]`, `[a][type@Internals]`, `[b][value@Internals]`, `[c][struct@Internals]`, `[d][variant@Internals]`, `[a][type@Internals2]`, `[b][value@Internals2]`.
Representative first code token: `pub enum Foo {`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`enum Foo`, `struct MyStruct`, `enum MyEnum`, `struct Internals`, `mod inside`, `struct Internals2`, `enum Internals2`) create the namespace, type, or diagnostic context under test. Annotated `//~` comments bind expected diagnostics to specific spans so stderr normalization can catch regressions.

## Dependencies
Rust dependencies/imports visible in the source include `pub use MyEnum::*;`, `use inside::*;`. It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc clean, markdown link collection, name resolution, and lint diagnostics.

## Risks
Diagnostic wording, span labels, or suggestion text can drift when rustdoc/rustc diagnostics change. Name-resolution tweaks may alter whether links resolve, warn once, or are filtered as private.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. Expected diagnostic markers: ERROR=5. Crate/item attributes observed include `#![deny(rustdoc::broken_intra_doc_links)`, `#![crate_name = "foo"`. The file has 35 lines, giving a compact UI-test surface for golden-output review.
