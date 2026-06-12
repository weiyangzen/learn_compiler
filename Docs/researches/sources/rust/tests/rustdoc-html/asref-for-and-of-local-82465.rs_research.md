# Research: sources/rust/tests/rustdoc-html/asref-for-and-of-local-82465.rs

## Purpose
- Rustdoc HTML regression fixture focused on `asref-for-and-of-local-82465`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/asref-for-and-of-local-82465.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 19 source lines.

## Important APIs/Data Structures
- `struct Local`
- `fn as_ref`
- `impl AsRef<str> for Local`
- `impl AsRef<Local> for str`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- `use std::convert::AsRef;`
- attribute `#[crate_name = "foo"]`
- test directive `//@ has foo/struct.Local.html '//h3[@class="code-header"]' 'impl AsRef<str> for Local'`
- test directive `//@ has - '//h3[@class="code-header"]' 'impl AsRef<Local> for str'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `asref-for-and-of-local-82465.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 2 compiletest/rustdoc directives
- directive `//@ has foo/struct.Local.html '//h3[@class="code-header"]' 'impl AsRef<str> for Local'`
- directive `//@ has - '//h3[@class="code-header"]' 'impl AsRef<Local> for str'`
