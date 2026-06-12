# Research: sources/rust/tests/rustdoc-html/default-trait-method-link.rs

## Purpose
- Rustdoc HTML regression fixture focused on `default-trait-method-link`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/default-trait-method-link.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 15 source lines.

## Important APIs/Data Structures
- `trait Foo`
- `fn req`
- `fn prov`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- test directive `//@ has foo/trait.Foo.html '//a[@href="trait.Foo.html#tymethod.req"]' 'req'`
- test directive `//@ has foo/trait.Foo.html '//a[@href="trait.Foo.html#method.prov"]' 'prov'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `default-trait-method-link.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 2 compiletest/rustdoc directives
- directive `//@ has foo/trait.Foo.html '//a[@href="trait.Foo.html#tymethod.req"]' 'req'`
- directive `//@ has foo/trait.Foo.html '//a[@href="trait.Foo.html#method.prov"]' 'prov'`
