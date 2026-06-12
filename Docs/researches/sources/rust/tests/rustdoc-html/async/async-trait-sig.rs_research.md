# Research: sources/rust/tests/rustdoc-html/async/async-trait-sig.rs

## Purpose
- Rustdoc HTML regression fixture focused on `async-trait-sig`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/async/async-trait-sig.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 13 source lines.

## Important APIs/Data Structures
- `trait Foo`
- `fn bar`
- `fn baz`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[allow(incomplete_features)]`
- test directive `//@ edition:2021`
- test directive `//@ has async_trait_sig/trait.Foo.html '//h4[@class="code-header"]' "async fn bar() -> i32"`
- test directive `//@ has async_trait_sig/trait.Foo.html '//h4[@class="code-header"]' "async fn baz() -> i32"`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `async`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 3 compiletest/rustdoc directives
- directive `//@ edition:2021`
- directive `//@ has async_trait_sig/trait.Foo.html '//h4[@class="code-header"]' "async fn bar() -> i32"`
- directive `//@ has async_trait_sig/trait.Foo.html '//h4[@class="code-header"]' "async fn baz() -> i32"`
