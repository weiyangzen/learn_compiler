# Research: sources/rust/tests/rustdoc-html/const-fn-76501.rs

## Purpose
- Rustdoc HTML regression fixture focused on `const-fn-76501`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/const-fn-76501.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 20 source lines.

## Important APIs/Data Structures
- `const fn`
- `struct Struct`
- `impl Struct`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name="foo"]`
- test directive `//@ has 'foo/fn.bloop.html' '//pre' 'pub const fn bloop() -> i32'`
- test directive `//@ has 'foo/struct.Struct.html' '//*[@class="method"]' \`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `const-fn-76501.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 2 compiletest/rustdoc directives
- directive `//@ has 'foo/fn.bloop.html' '//pre' 'pub const fn bloop() -> i32'`
- directive `//@ has 'foo/struct.Struct.html' '//*[@class="method"]' \`
