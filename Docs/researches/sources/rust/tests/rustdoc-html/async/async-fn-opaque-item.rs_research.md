# Research: sources/rust/tests/rustdoc-html/async/async-fn-opaque-item.rs

## Purpose
- Rustdoc HTML regression fixture focused on `async-fn-opaque-item`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/async/async-fn-opaque-item.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 15 source lines.

## Important APIs/Data Structures
- `fn test`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- test directive `//@ compile-flags: --document-private-items --crate-type=lib`
- test directive `//@ edition: 2021`
- test directive `//@ !has async_fn_opaque_item/opaque..html`
- test directive `//@ has async_fn_opaque_item/index.html`
- test directive `//@ count - '//*[@class="section-header"]' 1`
- test directive `//@ has - '//*[@class="section-header"]' 'Functions'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `async`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 6 compiletest/rustdoc directives
- directive `//@ compile-flags: --document-private-items --crate-type=lib`
- directive `//@ edition: 2021`
- directive `//@ !has async_fn_opaque_item/opaque..html`
- directive `//@ has async_fn_opaque_item/index.html`
- directive `//@ count - '//*[@class="section-header"]' 1`
- directive `//@ has - '//*[@class="section-header"]' 'Functions'`
