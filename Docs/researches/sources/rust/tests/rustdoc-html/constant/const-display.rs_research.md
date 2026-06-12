# Research: sources/rust/tests/rustdoc-html/constant/const-display.rs

## Purpose
- Rustdoc HTML regression fixture focused on `const-display`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/constant/const-display.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 92 source lines.

## Important APIs/Data Structures
- `const fn`
- `const unsafe`
- `mod unstable`
- `struct Foo`
- `struct Bar`
- `impl Foo`
- `impl Bar`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- attribute `#[stable(feature = "rust1", since = "1.0.0")]`
- attribute `#[feature(foo, foo2)]`
- attribute `#[feature(staged_api)]`
- test directive `//@ has 'foo/fn.foo.html' '//pre' 'pub fn foo() -> u32'`
- test directive `//@ has - '//span[@class="since"]' '1.0.0 (const: unstable)'`
- test directive `//@ has 'foo/fn.foo_unsafe.html' '//pre' 'pub unsafe fn foo_unsafe() -> u32'`
- test directive `//@ has 'foo/fn.foo2.html' '//pre' 'pub const fn foo2() -> u32'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `constant`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.
- Unsafe or foreign-interface constructs make signatures and generated docs sensitive to ABI and safety rendering rules.

## Test/Build Signals
- contains 23 compiletest/rustdoc directives
- directive `//@ has 'foo/fn.foo.html' '//pre' 'pub fn foo() -> u32'`
- directive `//@ has - '//span[@class="since"]' '1.0.0 (const: unstable)'`
- directive `//@ has 'foo/fn.foo_unsafe.html' '//pre' 'pub unsafe fn foo_unsafe() -> u32'`
- directive `//@ has 'foo/fn.foo2.html' '//pre' 'pub const fn foo2() -> u32'`
- directive `//@ !hasraw - '//span[@class="since"]'`
- directive `//@ has 'foo/fn.foo3.html' '//pre' 'pub const fn foo3() -> u32'`
