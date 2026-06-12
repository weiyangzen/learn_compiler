# Research: sources/rust/tests/rustdoc-html/constructor-imports.rs

## Purpose
- Rustdoc HTML regression fixture focused on `constructor-imports`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/constructor-imports.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 15 source lines.

## Important APIs/Data Structures
- `mod a`
- `struct Foo`
- `enum Bar`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- attribute `#[doc(no_inline)]`
- test directive `//@ count 'foo/index.html' '//*[code="pub use a::Foo;"]' 1`
- test directive `//@ count 'foo/index.html' '//*[code="pub use a::Bar::Baz;"]' 1`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `constructor-imports.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 2 compiletest/rustdoc directives
- directive `//@ count 'foo/index.html' '//*[code="pub use a::Foo;"]' 1`
- directive `//@ count 'foo/index.html' '//*[code="pub use a::Bar::Baz;"]' 1`
