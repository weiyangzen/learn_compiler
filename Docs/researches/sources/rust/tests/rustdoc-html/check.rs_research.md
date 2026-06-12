# Research: sources/rust/tests/rustdoc-html/check.rs

## Purpose
- Rustdoc HTML regression fixture focused on `check`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/check.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 5 source lines.

## Important APIs/Data Structures
- `fn foo`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 3 inline check directives against generated HTML.

## Dependencies
- test directive `//@ compile-flags: -Z unstable-options --check`
- test directive `//@ !has check/fn.foo.html`
- test directive `//@ !has check/index.html`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `check.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 3 compiletest/rustdoc directives
- directive `//@ compile-flags: -Z unstable-options --check`
- directive `//@ !has check/fn.foo.html`
- directive `//@ !has check/index.html`
