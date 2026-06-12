# Research: sources/rust/tests/rustdoc-html/crate-version-escape.rs

## Purpose
- Rustdoc HTML regression fixture focused on `crate-version-escape`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/crate-version-escape.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 5 source lines.

## Important APIs/Data Structures
- No named APIs or data structures are declared here; the file acts as a harness/configuration fixture.

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- test directive `//@ compile-flags: --crate-version=<script>alert("hi")</script> -Z unstable-options`
- test directive `//@ has 'foo/index.html' '//*[@class="version"]' '<script>alert("hi")</script>'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `crate-version-escape.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 2 compiletest/rustdoc directives
- directive `//@ compile-flags: --crate-version=<script>alert("hi")</script> -Z unstable-options`
- directive `//@ has 'foo/index.html' '//*[@class="version"]' '<script>alert("hi")</script>'`
