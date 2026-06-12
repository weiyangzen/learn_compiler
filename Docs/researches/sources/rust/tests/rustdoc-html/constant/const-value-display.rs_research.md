# Research: sources/rust/tests/rustdoc-html/constant/const-value-display.rs

## Purpose
- Rustdoc HTML regression fixture focused on `const-value-display`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/constant/const-value-display.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 9 source lines.

## Important APIs/Data Structures
- `const HOUR_IN_SECONDS`
- `const NEGATIVE`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- test directive `//@ has 'foo/constant.HOUR_IN_SECONDS.html'`
- test directive `//@ has - '//*[@class="rust item-decl"]//code' 'pub const HOUR_IN_SECONDS: u64 = _; // 3_600u64'`
- test directive `//@ has 'foo/constant.NEGATIVE.html'`
- test directive `//@ has - '//*[@class="rust item-decl"]//code' 'pub const NEGATIVE: i64 = _; // -3_600i64'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `constant`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 4 compiletest/rustdoc directives
- directive `//@ has 'foo/constant.HOUR_IN_SECONDS.html'`
- directive `//@ has - '//*[@class="rust item-decl"]//code' 'pub const HOUR_IN_SECONDS: u64 = _; // 3_600u64'`
- directive `//@ has 'foo/constant.NEGATIVE.html'`
- directive `//@ has - '//*[@class="rust item-decl"]//code' 'pub const NEGATIVE: i64 = _; // -3_600i64'`
