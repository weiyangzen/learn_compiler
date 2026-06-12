# Research: sources/rust/tests/rustdoc-html/deref/deref-const-fn.rs

## Purpose
- Rustdoc HTML regression fixture focused on `deref-const-fn`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/deref/deref-const-fn.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 38 source lines.

## Important APIs/Data Structures
- `struct Bar`
- `const fn`
- `struct Foo`
- `type Target`
- `fn deref`
- `impl Bar`
- `impl std::ops::Deref for Foo`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- attribute `#[feature(staged_api)]`
- attribute `#[stable(feature = "rust1", since = "1.0.0")]`
- test directive `//@ has 'foo/struct.Bar.html'`
- test directive `//@ has - '//*[@id="method.len"]' 'pub const fn len(&self) -> usize'`
- test directive `//@ has - '//*[@id="method.len"]//span[@class="since"]' 'const: 1.0.0'`
- test directive `//@ has 'foo/struct.Foo.html'`
- test directive `//@ has - '//*[@id="method.len"]' 'pub fn len(&self) -> usize'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `deref`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.

## Test/Build Signals
- contains 7 compiletest/rustdoc directives
- directive `//@ has 'foo/struct.Bar.html'`
- directive `//@ has - '//*[@id="method.len"]' 'pub const fn len(&self) -> usize'`
- directive `//@ has - '//*[@id="method.len"]//span[@class="since"]' 'const: 1.0.0'`
- directive `//@ has 'foo/struct.Foo.html'`
- directive `//@ has - '//*[@id="method.len"]' 'pub fn len(&self) -> usize'`
- directive `//@ has - '//*[@id="method.len"]//span[@class="since"]' '1.0.0'`
- directive `//@ !has - '//*[@id="method.len"]//span[@class="since"]' '(const: 1.0.0)'`
