# Research: sources/rust/tests/rustdoc-html/deprecated-future.rs

## Purpose
- Rustdoc HTML regression fixture focused on `deprecated-future`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/deprecated-future.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 6 source lines.

## Important APIs/Data Structures
- `struct S`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[deprecated(since = "99.99.99", note = "effectively never")]`
- test directive `//@ has deprecated_future/index.html '//*[@class="stab deprecated"]' \`
- test directive `//@ has deprecated_future/struct.S.html '//*[@class="stab deprecated"]' \`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `deprecated-future.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 2 compiletest/rustdoc directives
- directive `//@ has deprecated_future/index.html '//*[@class="stab deprecated"]' \`
- directive `//@ has deprecated_future/struct.S.html '//*[@class="stab deprecated"]' \`
