# Research: sources/rust/tests/rustdoc-html/auxiliary/ext-anon-fn-params.rs

## Purpose
- Rustdoc HTML regression fixture focused on `ext-anon-fn-params`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/auxiliary/ext-anon-fn-params.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 7 source lines.

## Important APIs/Data Structures
- `trait Trait`
- `fn required`
- `fn provided`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- test directive `//@ edition: 2015`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- Acts as an auxiliary crate for a neighboring rustdoc-html test rather than the primary checked fixture.
- path category `rustdoc-html`
- path category `auxiliary`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 1 compiletest/rustdoc directive
- directive `//@ edition: 2015`
