# Research: sources/rust/tests/rustdoc-html/crate-version-extra.rs

## Purpose
- Rustdoc HTML regression fixture focused on `crate-version-extra`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/crate-version-extra.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 7 source lines.

## Important APIs/Data Structures
- No named APIs or data structures are declared here; the file acts as a harness/configuration fixture.

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name="foo"]`
- test directive `//@ compile-flags: '--crate-version=1.3.37-nightly (203c57dbe 2023-09-17)'`
- test directive `//@ has 'foo/index.html' '//h2/span[@class="version"]' '1.3.37-nightly'`
- test directive `//@ has 'foo/index.html' '//nav[@class="sidebar"]/div[@class="version"]' '(203c57dbe 2023-09-17)'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `crate-version-extra.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 3 compiletest/rustdoc directives
- directive `//@ compile-flags: '--crate-version=1.3.37-nightly (203c57dbe 2023-09-17)'`
- directive `//@ has 'foo/index.html' '//h2/span[@class="version"]' '1.3.37-nightly'`
- directive `//@ has 'foo/index.html' '//nav[@class="sidebar"]/div[@class="version"]' '(203c57dbe 2023-09-17)'`
