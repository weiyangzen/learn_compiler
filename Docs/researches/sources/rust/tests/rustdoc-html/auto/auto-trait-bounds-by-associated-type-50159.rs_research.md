# Research: sources/rust/tests/rustdoc-html/auto/auto-trait-bounds-by-associated-type-50159.rs

## Purpose
- Rustdoc HTML regression fixture focused on `auto-trait-bounds-by-associated-type-50159`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/auto/auto-trait-bounds-by-associated-type-50159.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 27 source lines.

## Important APIs/Data Structures
- `trait Signal`
- `type Item`
- `trait Signal2`
- `type Item2`
- `struct Switch`
- `impl Signal2 for B where B: Signal<Item = C>,`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- test directive `//@ has foo/struct.Switch.html`
- test directive `//@ has - '//h3[@class="code-header"]' 'impl<B> Send for Switch<B>where <B as Signal>::Item: Send'`
- test directive `//@ has - '//h3[@class="code-header"]' 'impl<B> Sync for Switch<B>where <B as Signal>::Item: Sync'`
- test directive `//@ count - '//*[@id="implementations-list"]//*[@class="impl"]' 0`
- test directive `//@ count - '//*[@id="synthetic-implementations-list"]//*[@class="impl"]' 7`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `auto`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 5 compiletest/rustdoc directives
- directive `//@ has foo/struct.Switch.html`
- directive `//@ has - '//h3[@class="code-header"]' 'impl<B> Send for Switch<B>where <B as Signal>::Item: Send'`
- directive `//@ has - '//h3[@class="code-header"]' 'impl<B> Sync for Switch<B>where <B as Signal>::Item: Sync'`
- directive `//@ count - '//*[@id="implementations-list"]//*[@class="impl"]' 0`
- directive `//@ count - '//*[@id="synthetic-implementations-list"]//*[@class="impl"]' 7`
