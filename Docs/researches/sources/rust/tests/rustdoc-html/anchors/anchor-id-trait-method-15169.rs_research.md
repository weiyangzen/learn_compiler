# Research: sources/rust/tests/rustdoc-html/anchors/anchor-id-trait-method-15169.rs

## Purpose
- Rustdoc HTML regression fixture focused on `anchor-id-trait-method-15169`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/anchors/anchor-id-trait-method-15169.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 7 source lines.

## Important APIs/Data Structures
- `struct Foo`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name="issue_15169"]`
- test directive `//@ has issue_15169/struct.Foo.html '//*[@id="method.eq"]' 'fn eq'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `anchors`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 1 compiletest/rustdoc directive
- directive `//@ has issue_15169/struct.Foo.html '//*[@id="method.eq"]' 'fn eq'`
