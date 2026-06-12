# Research: sources/rust/tests/rustdoc-html/anchors/disambiguate-anchors-32890.rs

## Purpose
- Rustdoc HTML regression fixture focused on `disambiguate-anchors-32890`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/anchors/disambiguate-anchors-32890.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 20 source lines.

## Important APIs/Data Structures
- `struct Foo`
- `fn pass`
- `impl Foo<u8>`
- `impl Foo<u16>`
- `impl Foo<u32>`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name="issue_32890"]`
- test directive `//@ has issue_32890/struct.Foo.html`
- test directive `//@ has - '//a[@href="#method.pass"]' 'pass'`
- test directive `//@ has - '//a[@href="#method.pass-1"]' 'pass'`
- test directive `//@ has - '//a[@href="#method.pass-2"]' 'pass'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `anchors`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 4 compiletest/rustdoc directives
- directive `//@ has issue_32890/struct.Foo.html`
- directive `//@ has - '//a[@href="#method.pass"]' 'pass'`
- directive `//@ has - '//a[@href="#method.pass-1"]' 'pass'`
- directive `//@ has - '//a[@href="#method.pass-2"]' 'pass'`
