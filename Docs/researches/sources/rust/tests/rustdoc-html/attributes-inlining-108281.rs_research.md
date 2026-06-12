# Research: sources/rust/tests/rustdoc-html/attributes-inlining-108281.rs

## Purpose
- Rustdoc HTML regression fixture focused on `attributes-inlining-108281`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/attributes-inlining-108281.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 25 source lines.

## Important APIs/Data Structures
- `fn bar`
- `mod sub`
- `fn public`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- attribute `#[doc(hidden)]`
- attribute `#[doc(inline)]`
- test directive `//@ has 'foo/index.html'`
- test directive `//@ matches - '//dd' '^Displayed$'`
- test directive `//@ matches - '//dd' '^Hello\sDisplayed$'`
- test directive `//@ matches - '//dd' '^Public$'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `attributes-inlining-108281.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 4 compiletest/rustdoc directives
- directive `//@ has 'foo/index.html'`
- directive `//@ matches - '//dd' '^Displayed$'`
- directive `//@ matches - '//dd' '^Hello\sDisplayed$'`
- directive `//@ matches - '//dd' '^Public$'`
