# Research: sources/rust/tests/rustdoc-html/const-generics/const-generics-docs.rs

## Purpose
- Rustdoc HTML regression fixture focused on `const-generics-docs`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/const-generics/const-generics-docs.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 128 source lines.

## Important APIs/Data Structures
- `trait Trait`
- `struct Foo`
- `struct Bar`
- `const FOO_ASSOC`
- `fn hey`
- `fn test`
- `fn a_sink`
- `fn b_sink`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- `extern crate extern_crate;`
- attribute `#[crate_name = "foo"]`
- test directive `//@ edition:2018`
- test directive `//@ aux-build: extern_crate.rs`
- test directive `//@ has foo/fn.extern_fn.html '//pre[@class="rust item-decl"]' \`
- test directive `//@ has foo/struct.ExternTy.html '//pre[@class="rust item-decl"]' \`
- test directive `//@ has foo/type.TyAlias.html '//pre[@class="rust item-decl"]' \`
- test directive `//@ has foo/trait.WTrait.html '//pre[@class="rust item-decl"]' \`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `const-generics`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Unsafe or foreign-interface constructs make signatures and generated docs sensitive to ABI and safety rendering rules.

## Test/Build Signals
- contains 33 compiletest/rustdoc directives
- directive `//@ edition:2018`
- directive `//@ aux-build: extern_crate.rs`
- directive `//@ has foo/fn.extern_fn.html '//pre[@class="rust item-decl"]' \`
- directive `//@ has foo/struct.ExternTy.html '//pre[@class="rust item-decl"]' \`
- directive `//@ has foo/type.TyAlias.html '//pre[@class="rust item-decl"]' \`
- directive `//@ has foo/trait.WTrait.html '//pre[@class="rust item-decl"]' \`
- directive `//@ has - '//pre[@class="rust item-decl"]' 'fn hey<const P: usize>() -> usize'`
