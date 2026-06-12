# Research: sources/rust/tests/rustdoc-html/custom_code_classes.rs

## Purpose
- Rustdoc HTML regression fixture focused on `custom_code_classes`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/custom_code_classes.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 27 source lines.

## Important APIs/Data Structures
- `struct Bar`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- attribute `#[feature(no_core)]`
- attribute `#[no_core]`
- test directive `//@ has 'foo/struct.Bar.html'`
- test directive `//@ has - '//*[@id="main-content"]//pre[@class="language-whatever hoho-c"]' 'main;'`
- test directive `//@ has - '//*[@id="main-content"]//pre[@class="language-whatever2 haha-c"]' 'main;'`
- test directive `//@ has - '//*[@id="main-content"]//pre[@class="language-whatever4 huhu-c"]' 'main;'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `custom_code_classes.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.

## Test/Build Signals
- contains 4 compiletest/rustdoc directives
- directive `//@ has 'foo/struct.Bar.html'`
- directive `//@ has - '//*[@id="main-content"]//pre[@class="language-whatever hoho-c"]' 'main;'`
- directive `//@ has - '//*[@id="main-content"]//pre[@class="language-whatever2 haha-c"]' 'main;'`
- directive `//@ has - '//*[@id="main-content"]//pre[@class="language-whatever4 huhu-c"]' 'main;'`
