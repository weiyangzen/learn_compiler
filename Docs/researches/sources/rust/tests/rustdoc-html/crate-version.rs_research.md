# Research: sources/rust/tests/rustdoc-html/crate-version.rs

## Purpose
- Rustdoc HTML regression fixture focused on `crate-version`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/crate-version.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 3 source lines.

## Important APIs/Data Structures
- No named APIs or data structures are declared here; the file acts as a harness/configuration fixture.

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- test directive `//@ compile-flags: --crate-version=1.3.37`
- test directive `//@ has 'crate_version/index.html' '//*[@class="version"]' '1.3.37'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `crate-version.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 2 compiletest/rustdoc directives
- directive `//@ compile-flags: --crate-version=1.3.37`
- directive `//@ has 'crate_version/index.html' '//*[@class="version"]' '1.3.37'`
