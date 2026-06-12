# Research: sources/rust/tests/rustdoc-html/cross-crate-info/kitchen-sink/i.rs

## Purpose
- Rustdoc HTML regression fixture focused on `i`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/cross-crate-info/kitchen-sink/i.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 30 source lines.

## Important APIs/Data Structures
- No named APIs or data structures are declared here; the file acts as a harness/configuration fixture.

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- test directive `//@ aux-build:r.rs`
- test directive `//@ aux-build:q.rs`
- test directive `//@ aux-build:t.rs`
- test directive `//@ aux-build:s.rs`
- test directive `//@ build-aux-docs`
- test directive `//@ doc-flags:--enable-index-page`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `cross-crate-info`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 27 compiletest/rustdoc directives
- directive `//@ aux-build:r.rs`
- directive `//@ aux-build:q.rs`
- directive `//@ aux-build:t.rs`
- directive `//@ aux-build:s.rs`
- directive `//@ build-aux-docs`
- directive `//@ doc-flags:--enable-index-page`
- directive `//@ doc-flags:-Zunstable-options`
