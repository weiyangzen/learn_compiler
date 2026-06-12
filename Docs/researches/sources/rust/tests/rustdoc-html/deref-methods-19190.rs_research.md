# Research: sources/rust/tests/rustdoc-html/deref-methods-19190.rs

## Purpose
- Rustdoc HTML regression fixture focused on `deref-methods-19190`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/deref-methods-19190.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 23 source lines.

## Important APIs/Data Structures
- `struct Foo`
- `struct Bar`
- `fn foo`
- `fn static_foo`
- `type Target`
- `fn deref`
- `impl Foo`
- `impl Deref for Bar`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- `use std::ops::Deref;`
- attribute `#[crate_name="issue_19190"]`
- test directive `//@ has issue_19190/struct.Bar.html`
- test directive `//@ has - '//*[@id="method.foo"]//h4[@class="code-header"]' 'fn foo(&self)'`
- test directive `//@ has - '//*[@id="method.foo"]' 'fn foo(&self)'`
- test directive `//@ !has - '//*[@id="method.static_foo"]//h4[@class="code-header"]' 'fn static_foo()'`
- test directive `//@ !has - '//*[@id="method.static_foo"]' 'fn static_foo()'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `deref-methods-19190.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 5 compiletest/rustdoc directives
- directive `//@ has issue_19190/struct.Bar.html`
- directive `//@ has - '//*[@id="method.foo"]//h4[@class="code-header"]' 'fn foo(&self)'`
- directive `//@ has - '//*[@id="method.foo"]' 'fn foo(&self)'`
- directive `//@ !has - '//*[@id="method.static_foo"]//h4[@class="code-header"]' 'fn static_foo()'`
- directive `//@ !has - '//*[@id="method.static_foo"]' 'fn static_foo()'`
