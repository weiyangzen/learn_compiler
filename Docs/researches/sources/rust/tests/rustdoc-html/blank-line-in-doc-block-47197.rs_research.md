# Research: sources/rust/tests/rustdoc-html/blank-line-in-doc-block-47197.rs

## Purpose
- Rustdoc HTML regression fixture focused on `blank-line-in-doc-block-47197`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/blank-line-in-doc-block-47197.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 11 source lines.

## Important APIs/Data Structures
- `fn whose_woods_these_are_i_think_i_know`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name="foo"]`
- test directive `//@ has foo/fn.whose_woods_these_are_i_think_i_know.html`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `blank-line-in-doc-block-47197.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 1 compiletest/rustdoc directive
- directive `//@ has foo/fn.whose_woods_these_are_i_think_i_know.html`
