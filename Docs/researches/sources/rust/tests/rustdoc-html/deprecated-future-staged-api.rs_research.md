# Research: sources/rust/tests/rustdoc-html/deprecated-future-staged-api.rs

## Purpose
- Rustdoc HTML regression fixture focused on `deprecated-future-staged-api`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/deprecated-future-staged-api.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 18 source lines.

## Important APIs/Data Structures
- `struct S1`
- `struct S2`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[feature(staged_api)]`
- attribute `#[stable(feature = "deprecated_future_staged_api", since = "1.0.0")]`
- attribute `#[deprecated(since = "99.99.99", note = "effectively never")]`
- test directive `//@ has deprecated_future_staged_api/index.html '//*[@class="stab deprecated"]' \`
- test directive `//@ has deprecated_future_staged_api/struct.S1.html '//*[@class="stab deprecated"]' \`
- test directive `//@ has deprecated_future_staged_api/struct.S2.html '//*[@class="stab deprecated"]' \`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `deprecated-future-staged-api.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.

## Test/Build Signals
- contains 4 compiletest/rustdoc directives
- directive `//@ has deprecated_future_staged_api/index.html '//*[@class="stab deprecated"]' \`
- directive `//@ has deprecated_future_staged_api/struct.S1.html '//*[@class="stab deprecated"]' \`
- directive `//@ has deprecated_future_staged_api/struct.S2.html '//*[@class="stab deprecated"]' \`
