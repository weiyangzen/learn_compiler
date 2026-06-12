# Research: sources/rust/tests/rustdoc-html/array-links.rs

## Purpose
- Rustdoc HTML regression fixture focused on `array-links`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/array-links.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 28 source lines.

## Important APIs/Data Structures
- `struct MyBox`
- `fn alpha`
- `fn beta`
- `fn gamma`
- `fn delta`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- attribute `#[no_std]`
- test directive `//@ has 'foo/fn.alpha.html'`
- test directive `//@ snapshot link_slice_u32 - '//pre[@class="rust item-decl"]/code'`
- test directive `//@ has 'foo/fn.beta.html'`
- test directive `//@ snapshot link_slice_generic - '//pre[@class="rust item-decl"]/code'`
- test directive `//@ has 'foo/fn.gamma.html'`
- test directive `//@ snapshot link_box_u32 - '//pre[@class="rust item-decl"]/code'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `array-links.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- `no_std` coverage can miss assumptions made by rustdoc or compiler code paths that normally see `std`.

## Test/Build Signals
- contains 8 compiletest/rustdoc directives
- directive `//@ has 'foo/fn.alpha.html'`
- directive `//@ snapshot link_slice_u32 - '//pre[@class="rust item-decl"]/code'`
- directive `//@ has 'foo/fn.beta.html'`
- directive `//@ snapshot link_slice_generic - '//pre[@class="rust item-decl"]/code'`
- directive `//@ has 'foo/fn.gamma.html'`
- directive `//@ snapshot link_box_u32 - '//pre[@class="rust item-decl"]/code'`
- directive `//@ has 'foo/fn.delta.html'`
