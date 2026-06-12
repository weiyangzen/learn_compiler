# Research: sources/rust/tests/rustdoc-html/codeblock-title.rs

## Purpose
- Rustdoc HTML regression fixture focused on `codeblock-title`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/codeblock-title.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 25 source lines.

## Important APIs/Data Structures
- `fn bar`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- test directive `//@ has foo/fn.bar.html '//*[@class="example-wrap compile_fail"]/*[@class="tooltip"]' "ⓘ"`
- test directive `//@ has foo/fn.bar.html '//*[@class="example-wrap ignore"]/*[@class="tooltip"]' "ⓘ"`
- test directive `//@ has foo/fn.bar.html '//*[@class="example-wrap should_panic"]/*[@class="tooltip"]' "ⓘ"`
- test directive `//@ has foo/fn.bar.html '//*[@title="This example runs with edition 2018"]' "ⓘ"`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `codeblock-title.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 4 compiletest/rustdoc directives
- directive `//@ has foo/fn.bar.html '//*[@class="example-wrap compile_fail"]/*[@class="tooltip"]' "ⓘ"`
- directive `//@ has foo/fn.bar.html '//*[@class="example-wrap ignore"]/*[@class="tooltip"]' "ⓘ"`
- directive `//@ has foo/fn.bar.html '//*[@class="example-wrap should_panic"]/*[@class="tooltip"]' "ⓘ"`
- directive `//@ has foo/fn.bar.html '//*[@title="This example runs with edition 2018"]' "ⓘ"`
