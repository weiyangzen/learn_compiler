# Research: sources/rust/tests/rustdoc-html/deref/deref-to-primitive.rs

## Purpose
- Rustdoc HTML regression fixture focused on `deref-to-primitive`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/deref/deref-to-primitive.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 15 source lines.

## Important APIs/Data Structures
- `struct Foo`
- `type Target`
- `fn deref`
- `impl std::ops::Deref for Foo`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- test directive `//@ has 'foo/struct.Foo.html'`
- test directive `//@ has - '//*[@id="deref-methods-i32"]' 'Methods from Deref<Target = i32>'`
- test directive `//@ has - '//*[@id="deref-methods-i32-1"]//*[@id="associatedconstant.BITS"]/h4' \`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `deref`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 3 compiletest/rustdoc directives
- directive `//@ has 'foo/struct.Foo.html'`
- directive `//@ has - '//*[@id="deref-methods-i32"]' 'Methods from Deref<Target = i32>'`
- directive `//@ has - '//*[@id="deref-methods-i32-1"]//*[@id="associatedconstant.BITS"]/h4' \`
