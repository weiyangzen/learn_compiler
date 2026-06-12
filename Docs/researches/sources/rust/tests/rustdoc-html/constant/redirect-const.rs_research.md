# Research: sources/rust/tests/rustdoc-html/constant/redirect-const.rs

## Purpose
- Rustdoc HTML regression fixture focused on `redirect-const`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/constant/redirect-const.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 13 source lines.

## Important APIs/Data Structures
- `mod hidden`
- `static STATIC_FOO`
- `const CONST_FOO`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name="foo"]`
- test directive `//@ has foo/hidden/static.STATIC_FOO.html`
- test directive `//@ has - '//p/a' '../../foo/static.STATIC_FOO.html'`
- test directive `//@ has foo/hidden/constant.CONST_FOO.html`
- test directive `//@ has - '//p/a' '../../foo/constant.CONST_FOO.html'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `constant`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 4 compiletest/rustdoc directives
- directive `//@ has foo/hidden/static.STATIC_FOO.html`
- directive `//@ has - '//p/a' '../../foo/static.STATIC_FOO.html'`
- directive `//@ has foo/hidden/constant.CONST_FOO.html`
- directive `//@ has - '//p/a' '../../foo/constant.CONST_FOO.html'`
