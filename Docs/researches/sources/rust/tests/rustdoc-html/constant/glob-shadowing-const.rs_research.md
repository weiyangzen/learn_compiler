# Research: sources/rust/tests/rustdoc-html/constant/glob-shadowing-const.rs

## Purpose
- Rustdoc HTML regression fixture focused on `glob-shadowing-const`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/constant/glob-shadowing-const.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 20 source lines.

## Important APIs/Data Structures
- `mod sub4`
- `const X`
- `mod inner`
- `fn main`

## Control Flow
- `fn main() { assert_eq!(X, 1); }`
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name="foo"]`
- attribute `#[doc(inline)]`
- test directive `//@ has 'foo/index.html'`
- test directive `//@ has - '//dd' '1'`
- test directive `//@ !has - '//dd' '0'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `constant`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 3 compiletest/rustdoc directives
- directive `//@ has 'foo/index.html'`
- directive `//@ has - '//dd' '1'`
- directive `//@ !has - '//dd' '0'`
- runtime/build assertions in the file determine pass/fail behavior
