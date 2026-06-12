# Research: sources/rust/tests/rustdoc-html/doc-attr-comment-mix-42760.rs

## Purpose
- Rustdoc HTML regression fixture focused on `doc-attr-comment-mix-42760`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/doc-attr-comment-mix-42760.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 18 source lines.

## Important APIs/Data Structures
- `struct NonGen`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name="foo"]`
- attribute `#[allow(rustdoc::invalid_rust_codeblocks)]`
- attribute `#[doc="Hello there!"]`
- test directive `//@ has foo/struct.NonGen.html`
- test directive `//@ has - '//h2' 'Example'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `doc-attr-comment-mix-42760.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 2 compiletest/rustdoc directives
- directive `//@ has foo/struct.NonGen.html`
- directive `//@ has - '//h2' 'Example'`
