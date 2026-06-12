# Research: sources/rust/tests/rustdoc-html/anchors/anchor-id-duplicate-method-name-25001.rs

## Purpose
- Rustdoc HTML regression fixture focused on `anchor-id-duplicate-method-name-25001`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/anchors/anchor-id-duplicate-method-name-25001.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 46 source lines.

## Important APIs/Data Structures
- `struct Foo`
- `trait Bar`
- `type Item`
- `fn quux`
- `fn pass`
- `impl Foo<u8>`
- `impl Foo<u16>`
- `impl Foo<u32>`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name="issue_25001"]`
- test directive `//@ has issue_25001/struct.Foo.html`
- test directive `//@ has - '//*[@id="method.pass"]//h4[@class="code-header"]' 'fn pass()'`
- test directive `//@ has - '//*[@id="method.pass-1"]//h4[@class="code-header"]' 'fn pass() -> usize'`
- test directive `//@ has - '//*[@id="method.pass-2"]//h4[@class="code-header"]' 'fn pass() -> isize'`
- test directive `//@ has - '//*[@id="associatedtype.Item"]//h4[@class="code-header"]' 'type Item = T'`
- test directive `//@ has - '//*[@id="method.quux"]//h4[@class="code-header"]' 'fn quux(self)'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `anchors`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 10 compiletest/rustdoc directives
- directive `//@ has issue_25001/struct.Foo.html`
- directive `//@ has - '//*[@id="method.pass"]//h4[@class="code-header"]' 'fn pass()'`
- directive `//@ has - '//*[@id="method.pass-1"]//h4[@class="code-header"]' 'fn pass() -> usize'`
- directive `//@ has - '//*[@id="method.pass-2"]//h4[@class="code-header"]' 'fn pass() -> isize'`
- directive `//@ has - '//*[@id="associatedtype.Item"]//h4[@class="code-header"]' 'type Item = T'`
- directive `//@ has - '//*[@id="method.quux"]//h4[@class="code-header"]' 'fn quux(self)'`
- directive `//@ has - '//*[@id="associatedtype.Item-1"]//h4[@class="code-header"]' "type Item = &'a T"`
