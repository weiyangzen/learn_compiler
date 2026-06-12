# Research: sources/rust/tests/rustdoc-html/const-generics/const-param-type-references-generics.rs

## Purpose
- Rustdoc HTML regression fixture focused on `const-param-type-references-generics`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/const-generics/const-param-type-references-generics.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 16 source lines.

## Important APIs/Data Structures
- `struct Bar`
- `fn takes`
- `fn instantiate`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[allow(incomplete_features)]`
- attribute `#[feature(adt_const_params, generic_const_parameter_types)]`
- attribute `#[crate_name = "foo"]`
- test directive `//@ has foo/struct.Bar.html '//pre[@class="rust item-decl"]' 'pub struct Bar<const N: usize, const M: [u8; N]>'`
- test directive `//@ has foo/fn.takes.html '//pre[@class="rust item-decl"]' 'pub fn takes<const N: usize, const M: [u8; N]>(_: Bar<N, M>)'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `const-generics`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.

## Test/Build Signals
- contains 2 compiletest/rustdoc directives
- directive `//@ has foo/struct.Bar.html '//pre[@class="rust item-decl"]' 'pub struct Bar<const N: usize, const M: [u8; N]>'`
- directive `//@ has foo/fn.takes.html '//pre[@class="rust item-decl"]' 'pub fn takes<const N: usize, const M: [u8; N]>(_: Bar<N, M>)'`
