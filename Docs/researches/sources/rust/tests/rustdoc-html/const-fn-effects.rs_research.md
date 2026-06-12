# Research: sources/rust/tests/rustdoc-html/const-fn-effects.rs

## Purpose
- Rustdoc HTML regression fixture focused on `const-fn-effects`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/const-fn-effects.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 18 source lines.

## Important APIs/Data Structures
- `const fn`
- `struct Foo`
- `impl Foo`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- test directive `//@ has foo/fn.bar.html`
- test directive `//@ has - '//pre[@class="rust item-decl"]' 'pub const fn bar() -> '`
- test directive `//@ has foo/struct.Foo.html`
- test directive `//@ has - '//*[@class="method"]' 'const fn new()'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `const-fn-effects.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 4 compiletest/rustdoc directives
- directive `//@ has foo/fn.bar.html`
- directive `//@ has - '//pre[@class="rust item-decl"]' 'pub const fn bar() -> '`
- directive `//@ has foo/struct.Foo.html`
- directive `//@ has - '//*[@class="method"]' 'const fn new()'`
