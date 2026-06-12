# Research: sources/rust/tests/rustdoc-html/constant/const-doc.rs

## Purpose
- Rustdoc HTML regression fixture focused on `const-doc`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/constant/const-doc.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 19 source lines.

## Important APIs/Data Structures
- `struct Foo`
- `struct ContentType`
- `const Any`
- `impl ContentType`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- `use std::marker::PhantomData;`
- test directive `//@ has const_doc/struct.ContentType.html`
- test directive `//@ has - '//*[@id="associatedconstant.Any"]' 'const Any: ContentType'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `constant`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 2 compiletest/rustdoc directives
- directive `//@ has const_doc/struct.ContentType.html`
- directive `//@ has - '//*[@id="associatedconstant.Any"]' 'const Any: ContentType'`
