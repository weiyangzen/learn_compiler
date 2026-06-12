# Research: sources/rust/tests/rustdoc-html/cross-crate-info/cargo-transitive/s.rs

## Purpose
- Rustdoc HTML regression fixture focused on `s`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/cross-crate-info/cargo-transitive/s.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 24 source lines.

## Important APIs/Data Structures
- `struct Sierra`
- `impl t::Tango for Sierra`
- `extern crate t`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- `extern crate t;`
- test directive `//@ aux-build:t.rs`
- test directive `//@ build-aux-docs`
- test directive `//@ doc-flags:--enable-index-page`
- test directive `//@ doc-flags:-Zunstable-options`
- test directive `//@ has index.html`
- test directive `//@ has index.html '//h1' 'List of all crates'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `cross-crate-info`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Unsafe or foreign-interface constructs make signatures and generated docs sensitive to ABI and safety rendering rules.

## Test/Build Signals
- contains 17 compiletest/rustdoc directives
- directive `//@ aux-build:t.rs`
- directive `//@ build-aux-docs`
- directive `//@ doc-flags:--enable-index-page`
- directive `//@ doc-flags:-Zunstable-options`
- directive `//@ has index.html`
- directive `//@ has index.html '//h1' 'List of all crates'`
- directive `//@ has index.html '//ul[@class="all-items"]//a[@href="q/index.html"]' 'q'`
