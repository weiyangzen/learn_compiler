# Research: sources/rust/tests/rustdoc-html/deref-mut-35169.rs

## Purpose
- Rustdoc HTML regression fixture focused on `deref-mut-35169`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/deref-mut-35169.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 38 source lines.

## Important APIs/Data Structures
- `struct Foo`
- `struct Bar`
- `fn by_ref`
- `fn by_explicit_ref`
- `fn by_mut_ref`
- `fn by_explicit_mut_ref`
- `fn by_explicit_box`
- `fn by_explicit_self_box`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- `use std::ops::Deref;`
- attribute `#[crate_name="foo"]`
- test directive `//@ has foo/struct.Bar.html`
- test directive `//@ has - '//*[@id="method.by_ref"]//h4[@class="code-header"]' 'fn by_ref(&self)'`
- test directive `//@ has - '//*[@id="method.by_ref"]' 'fn by_ref(&self)'`
- test directive `//@ has - '//*[@id="method.by_explicit_ref"]//h4[@class="code-header"]' 'fn by_explicit_ref(self: &Foo)'`
- test directive `//@ has - '//*[@id="method.by_explicit_ref"]' 'fn by_explicit_ref(self: &Foo)'`
- test directive `//@ !has - '//*[@id="method.by_mut_ref"]//h4[@class="code-header"]' 'fn by_mut_ref(&mut self)'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `deref-mut-35169.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 15 compiletest/rustdoc directives
- directive `//@ has foo/struct.Bar.html`
- directive `//@ has - '//*[@id="method.by_ref"]//h4[@class="code-header"]' 'fn by_ref(&self)'`
- directive `//@ has - '//*[@id="method.by_ref"]' 'fn by_ref(&self)'`
- directive `//@ has - '//*[@id="method.by_explicit_ref"]//h4[@class="code-header"]' 'fn by_explicit_ref(self: &Foo)'`
- directive `//@ has - '//*[@id="method.by_explicit_ref"]' 'fn by_explicit_ref(self: &Foo)'`
- directive `//@ !has - '//*[@id="method.by_mut_ref"]//h4[@class="code-header"]' 'fn by_mut_ref(&mut self)'`
- directive `//@ !has - '//*[@id="method.by_mut_ref"]' 'fn by_mut_ref(&mut self)'`
