# Research: sources/rust/tests/rustdoc-html/auto/auto-trait-negative-impl-55321.rs

## Purpose
- Rustdoc HTML regression fixture focused on `auto-trait-negative-impl-55321`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/auto/auto-trait-negative-impl-55321.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 21 source lines.

## Important APIs/Data Structures
- `struct A`
- `struct B`
- `impl !Send for A`
- `impl !Sync for A`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name="foo"]`
- attribute `#[feature(negative_impls)]`
- test directive `//@ has foo/struct.A.html`
- test directive `//@ has - '//*[@id="trait-implementations-list"]//*[@class="impl"]//h3[@class="code-header"]' \`
- test directive `//@ has foo/struct.B.html`
- test directive `//@ has - '//*[@id="synthetic-implementations-list"]//*[@class="impl"]//h3[@class="code-header"]' \`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `auto`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.

## Test/Build Signals
- contains 6 compiletest/rustdoc directives
- directive `//@ has foo/struct.A.html`
- directive `//@ has - '//*[@id="trait-implementations-list"]//*[@class="impl"]//h3[@class="code-header"]' \`
- directive `//@ has foo/struct.B.html`
- directive `//@ has - '//*[@id="synthetic-implementations-list"]//*[@class="impl"]//h3[@class="code-header"]' \`
