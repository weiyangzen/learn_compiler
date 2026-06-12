# Research: sources/rust/tests/rustdoc-html/auto/auto-traits.rs

## Purpose
- Rustdoc HTML regression fixture focused on `auto-traits`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/auto/auto-traits.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 13 source lines.

## Important APIs/Data Structures
- `extern crate auto_traits`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- `extern crate auto_traits;`
- attribute `#[feature(auto_traits)]`
- attribute `#[crate_name = "foo"]`
- test directive `//@ aux-build:auto-traits.rs`
- test directive `//@ has 'foo/trait.Foo.html' '//pre' 'pub unsafe auto trait Foo'`
- test directive `//@ has 'foo/trait.Bar.html' '//pre' 'pub unsafe auto trait Bar'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `auto`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.
- Unsafe or foreign-interface constructs make signatures and generated docs sensitive to ABI and safety rendering rules.

## Test/Build Signals
- contains 3 compiletest/rustdoc directives
- directive `//@ aux-build:auto-traits.rs`
- directive `//@ has 'foo/trait.Foo.html' '//pre' 'pub unsafe auto trait Foo'`
- directive `//@ has 'foo/trait.Bar.html' '//pre' 'pub unsafe auto trait Bar'`
