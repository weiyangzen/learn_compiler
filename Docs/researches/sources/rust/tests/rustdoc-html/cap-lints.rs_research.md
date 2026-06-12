# Research: sources/rust/tests/rustdoc-html/cap-lints.rs

## Purpose
- Rustdoc HTML regression fixture focused on `cap-lints`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/cap-lints.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 9 source lines.

## Important APIs/Data Structures
- `struct Foo`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[deny(warnings)]`
- test directive `//@ has cap_lints/struct.Foo.html //* 'Foo'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `cap-lints.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 1 compiletest/rustdoc directive
- directive `//@ has cap_lints/struct.Foo.html //* 'Foo'`
