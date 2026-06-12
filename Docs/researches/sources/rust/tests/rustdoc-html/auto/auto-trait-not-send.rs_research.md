# Research: sources/rust/tests/rustdoc-html/auto/auto-trait-not-send.rs

## Purpose
- Rustdoc HTML regression fixture focused on `auto-trait-not-send`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/auto/auto-trait-not-send.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 8 source lines.

## Important APIs/Data Structures
- `struct Foo`
- `trait Whatever`
- `impl Whatever for T`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- test directive `//@ has 'foo/struct.Foo.html'`
- test directive `//@ has - '//*[@id="impl-Send-for-Foo"]' 'impl !Send for Foo'`
- test directive `//@ has - '//*[@id="impl-Sync-for-Foo"]' 'impl !Sync for Foo'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `auto`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 3 compiletest/rustdoc directives
- directive `//@ has 'foo/struct.Foo.html'`
- directive `//@ has - '//*[@id="impl-Send-for-Foo"]' 'impl !Send for Foo'`
- directive `//@ has - '//*[@id="impl-Sync-for-Foo"]' 'impl !Sync for Foo'`
