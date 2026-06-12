# Research: sources/rust/tests/rustdoc-html/all.rs

## Purpose
- Rustdoc HTML regression fixture focused on `all`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/all.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 28 source lines.

## Important APIs/Data Structures
- `struct Struct`
- `enum Enum`
- `const CONST`
- `static STATIC`
- `fn function`
- `mod private_module`
- `struct ReexportedStruct`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- test directive `//@ has foo/all.html '//a[@href="struct.Struct.html"]' 'Struct'`
- test directive `//@ has foo/all.html '//a[@href="enum.Enum.html"]' 'Enum'`
- test directive `//@ has foo/all.html '//a[@href="union.Union.html"]' 'Union'`
- test directive `//@ has foo/all.html '//a[@href="constant.CONST.html"]' 'CONST'`
- test directive `//@ has foo/all.html '//a[@href="static.STATIC.html"]' 'STATIC'`
- test directive `//@ has foo/all.html '//a[@href="fn.function.html"]' 'function'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `all.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 8 compiletest/rustdoc directives
- directive `//@ has foo/all.html '//a[@href="struct.Struct.html"]' 'Struct'`
- directive `//@ has foo/all.html '//a[@href="enum.Enum.html"]' 'Enum'`
- directive `//@ has foo/all.html '//a[@href="union.Union.html"]' 'Union'`
- directive `//@ has foo/all.html '//a[@href="constant.CONST.html"]' 'CONST'`
- directive `//@ has foo/all.html '//a[@href="static.STATIC.html"]' 'STATIC'`
- directive `//@ has foo/all.html '//a[@href="fn.function.html"]' 'function'`
- directive `//@ has foo/all.html '//a[@href="struct.ReexportedStruct.html"]' 'ReexportedStruct'`
