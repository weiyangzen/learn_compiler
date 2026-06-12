# Research: sources/rust/tests/rustdoc-html/cross-crate-links.rs

## Purpose
- Rustdoc HTML regression fixture focused on `cross-crate-links`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/cross-crate-links.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 59 source lines.

## Important APIs/Data Structures
- `extern crate all_item_types`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- `extern crate all_item_types;`
- attribute `#[crate_name = "foo"]`
- attribute `#[doc(no_inline)]`
- test directive `//@ aux-build:all-item-types.rs`
- test directive `//@ build-aux-docs`
- test directive `//@ has 'foo/index.html' '//a[@href="../all_item_types/foo_mod/index.html"]' 'foo_mod'`
- test directive `//@ has 'foo/index.html' '//a[@href="../all_item_types/fn.foo_ffn.html"]' 'foo_ffn'`
- test directive `//@ has 'foo/index.html' '//a[@href="../all_item_types/static.FOO_FSTATIC.html"]' 'FOO_FSTATIC'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `cross-crate-links.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Unsafe or foreign-interface constructs make signatures and generated docs sensitive to ABI and safety rendering rules.

## Test/Build Signals
- contains 15 compiletest/rustdoc directives
- directive `//@ aux-build:all-item-types.rs`
- directive `//@ build-aux-docs`
- directive `//@ has 'foo/index.html' '//a[@href="../all_item_types/foo_mod/index.html"]' 'foo_mod'`
- directive `//@ has 'foo/index.html' '//a[@href="../all_item_types/fn.foo_ffn.html"]' 'foo_ffn'`
- directive `//@ has 'foo/index.html' '//a[@href="../all_item_types/static.FOO_FSTATIC.html"]' 'FOO_FSTATIC'`
- directive `//@ has 'foo/index.html' '//a[@href="../all_item_types/foreigntype.FooFType.html"]' 'FooFType'`
- directive `//@ has 'foo/index.html' '//a[@href="../all_item_types/fn.foo_fn.html"]' 'foo_fn'`
