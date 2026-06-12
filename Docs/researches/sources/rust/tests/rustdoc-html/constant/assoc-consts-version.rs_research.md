# Research: sources/rust/tests/rustdoc-html/constant/assoc-consts-version.rs

## Purpose
- Rustdoc HTML regression fixture focused on `assoc-consts-version`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/constant/assoc-consts-version.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 15 source lines.

## Important APIs/Data Structures
- `struct SomeStruct`
- `const SOME_CONST`
- `impl SomeStruct`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- attribute `#[feature(staged_api)]`
- attribute `#[stable(since="1.1.1", feature="rust1")]`
- test directive `//@ has 'foo/struct.SomeStruct.html' \`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `constant`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.

## Test/Build Signals
- contains 1 compiletest/rustdoc directive
- directive `//@ has 'foo/struct.SomeStruct.html' \`
