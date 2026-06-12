# Research: sources/rust/tests/rustdoc-html/decl-trailing-whitespace.rs

## Purpose
- Rustdoc HTML regression fixture focused on `decl-trailing-whitespace`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/decl-trailing-whitespace.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 30 source lines.

## Important APIs/Data Structures
- `struct Error`
- `trait Write`
- `fn poll_write`
- `fn poll_flush`
- `fn poll_close`
- `fn poll_write_vectored`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- test directive `//@ has 'foo/trait.Write.html'`
- test directive `//@ snapshot 'declaration' - '//*[@class="rust item-decl"]//code'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `decl-trailing-whitespace.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 2 compiletest/rustdoc directives
- directive `//@ has 'foo/trait.Write.html'`
- directive `//@ snapshot 'declaration' - '//*[@class="rust item-decl"]//code'`
