# Research: sources/rust/tests/rustdoc-html/constant/const-effect-param.rs

## Purpose
- Rustdoc HTML regression fixture focused on `const-effect-param`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/constant/const-effect-param.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 13 source lines.

## Important APIs/Data Structures
- `const trait`
- `fn f`
- `const fn`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- attribute `#[feature(const_trait_impl)]`
- test directive `//@ has foo/fn.g.html`
- test directive `//@ has - '//pre[@class="rust item-decl"]' 'pub const fn g<T: Tr>()'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `constant`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.

## Test/Build Signals
- contains 2 compiletest/rustdoc directives
- directive `//@ has foo/fn.g.html`
- directive `//@ has - '//pre[@class="rust item-decl"]' 'pub const fn g<T: Tr>()'`
