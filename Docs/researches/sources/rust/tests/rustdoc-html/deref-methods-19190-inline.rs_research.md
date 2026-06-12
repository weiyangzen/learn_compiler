# Research: sources/rust/tests/rustdoc-html/deref-methods-19190-inline.rs

## Purpose
- Rustdoc HTML regression fixture focused on `deref-methods-19190-inline`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/deref-methods-19190-inline.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 30 source lines.

## Important APIs/Data Structures
- `struct MyBar`
- `type Target`
- `fn deref`
- `impl Deref for MyBar`
- `extern crate issue_19190_3`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- `use std::ops::Deref;`
- `use issue_19190_3::Baz;`
- `extern crate issue_19190_3;`
- attribute `#[crate_name="issue_19190_3"]`
- test directive `//@ aux-build:issue-19190-3.rs`
- test directive `//@ ignore-cross-compile`
- test directive `//@ has issue_19190_3/struct.Foo.html`
- test directive `//@ has - '//*[@id="method.as_str"]' 'fn as_str(&self) -> &str'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `deref-methods-19190-inline.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Unsafe or foreign-interface constructs make signatures and generated docs sensitive to ABI and safety rendering rules.

## Test/Build Signals
- contains 11 compiletest/rustdoc directives
- directive `//@ aux-build:issue-19190-3.rs`
- directive `//@ ignore-cross-compile`
- directive `//@ has issue_19190_3/struct.Foo.html`
- directive `//@ has - '//*[@id="method.as_str"]' 'fn as_str(&self) -> &str'`
- directive `//@ !has - '//*[@id="method.new"]' 'fn new() -> String'`
- directive `//@ has issue_19190_3/struct.Bar.html`
- directive `//@ has - '//*[@id="method.baz"]' 'fn baz(&self)'`
