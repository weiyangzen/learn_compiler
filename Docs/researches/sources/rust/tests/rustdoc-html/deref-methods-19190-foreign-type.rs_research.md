# Research: sources/rust/tests/rustdoc-html/deref-methods-19190-foreign-type.rs

## Purpose
- Rustdoc HTML regression fixture focused on `deref-methods-19190-foreign-type`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/deref-methods-19190-foreign-type.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 16 source lines.

## Important APIs/Data Structures
- `struct Bar`
- `type Target`
- `fn deref`
- `impl Deref for Bar`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- `use std::ops::Deref;`
- attribute `#[crate_name="issue_19190_2"]`
- test directive `//@ has issue_19190_2/struct.Bar.html`
- test directive `//@ !has - '//*[@id="method.new"]' 'fn new() -> String'`
- test directive `//@ has - '//*[@id="method.as_str"]' 'fn as_str(&self) -> &str'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `deref-methods-19190-foreign-type.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 3 compiletest/rustdoc directives
- directive `//@ has issue_19190_2/struct.Bar.html`
- directive `//@ !has - '//*[@id="method.new"]' 'fn new() -> String'`
- directive `//@ has - '//*[@id="method.as_str"]' 'fn as_str(&self) -> &str'`
