# Research: sources/rust/tests/rustdoc-html/auxiliary/issue-106421-force-unstable.rs

## Purpose
- Rustdoc HTML regression fixture focused on `issue-106421-force-unstable`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/auxiliary/issue-106421-force-unstable.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 9 source lines.

## Important APIs/Data Structures
- `struct FatalError`
- `fn raise`
- `impl FatalError`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name="foo"]`
- test directive `//@ compile-flags: -Zforce-unstable-if-unmarked`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- Acts as an auxiliary crate for a neighboring rustdoc-html test rather than the primary checked fixture.
- path category `rustdoc-html`
- path category `auxiliary`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 1 compiletest/rustdoc directive
- directive `//@ compile-flags: -Zforce-unstable-if-unmarked`
