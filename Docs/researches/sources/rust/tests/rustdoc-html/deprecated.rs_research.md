# Research: sources/rust/tests/rustdoc-html/deprecated.rs

## Purpose
- Rustdoc HTML regression fixture focused on `deprecated`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/deprecated.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 37 source lines.

## Important APIs/Data Structures
- `struct S`
- `struct T`
- `struct U`
- `struct V`
- `struct W`
- `struct X`
- `struct Y`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[deprecated(since = "1.0.0", note = "text")]`
- attribute `#[deprecated(since = "1.0.0")]`
- attribute `#[deprecated(note = "text")]`
- attribute `#[deprecated]`
- test directive `//@ has deprecated/index.html '//dt/span[@class="stab deprecated"]' 'Deprecated'`
- test directive `//@ has - '//dd' 'Deprecated docs'`
- test directive `//@ has deprecated/struct.S.html '//*[@class="stab deprecated"]' \`
- test directive `//@ matches deprecated/index.html '//dd' '^Docs'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `deprecated.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 10 compiletest/rustdoc directives
- directive `//@ has deprecated/index.html '//dt/span[@class="stab deprecated"]' 'Deprecated'`
- directive `//@ has - '//dd' 'Deprecated docs'`
- directive `//@ has deprecated/struct.S.html '//*[@class="stab deprecated"]' \`
- directive `//@ matches deprecated/index.html '//dd' '^Docs'`
- directive `//@ matches deprecated/struct.U.html '//*[@class="stab deprecated"]' \`
- directive `//@ matches deprecated/struct.V.html '//*[@class="stab deprecated"]' \`
- directive `//@ matches deprecated/struct.W.html '//*[@class="stab deprecated"]' \`
