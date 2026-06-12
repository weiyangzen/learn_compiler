# Research: sources/rust/tests/rustdoc-html/auto/auto-trait-bounds-inference-variables-54705.rs

## Purpose
- Rustdoc HTML regression fixture focused on `auto-trait-bounds-inference-variables-54705`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/auto/auto-trait-bounds-inference-variables-54705.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 30 source lines.

## Important APIs/Data Structures
- `trait ScopeHandle`
- `struct ScopeFutureContents`
- `struct ScopeFuture`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name="foo"]`
- test directive `//@ has foo/struct.ScopeFutureContents.html`
- test directive `//@ has - '//*[@id="synthetic-implementations-list"]//*[@class="impl"]//h3[@class="code-header"]' \`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `auto`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Unsafe or foreign-interface constructs make signatures and generated docs sensitive to ABI and safety rendering rules.

## Test/Build Signals
- contains 3 compiletest/rustdoc directives
- directive `//@ has foo/struct.ScopeFutureContents.html`
- directive `//@ has - '//*[@id="synthetic-implementations-list"]//*[@class="impl"]//h3[@class="code-header"]' \`
