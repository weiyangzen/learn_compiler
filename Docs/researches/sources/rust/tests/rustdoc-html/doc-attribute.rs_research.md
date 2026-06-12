# Research: sources/rust/tests/rustdoc-html/doc-attribute.rs

## Purpose
- Rustdoc HTML regression fixture focused on `doc-attribute`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/doc-attribute.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 24 source lines.

## Important APIs/Data Structures
- `mod foo`
- `mod bar`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- attribute `#[feature(rustdoc_internals)]`
- attribute `#[doc(attribute = "no_mangle")]`
- attribute `#[doc(attribute = "repr")]`
- test directive `//@ has foo/index.html '//h2[@id="attribute-docs"]' 'Attributes'`
- test directive `//@ has foo/index.html '//a[@href="attribute.no_mangle.html"]' 'no_mangle'`
- test directive `//@ has foo/index.html '//div[@class="sidebar-elems"]//li/a' 'Attributes'`
- test directive `//@ has foo/index.html '//div[@class="sidebar-elems"]//li/a/@href' '#attribute-docs'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `doc-attribute.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.

## Test/Build Signals
- contains 11 compiletest/rustdoc directives
- directive `//@ has foo/index.html '//h2[@id="attribute-docs"]' 'Attributes'`
- directive `//@ has foo/index.html '//a[@href="attribute.no_mangle.html"]' 'no_mangle'`
- directive `//@ has foo/index.html '//div[@class="sidebar-elems"]//li/a' 'Attributes'`
- directive `//@ has foo/index.html '//div[@class="sidebar-elems"]//li/a/@href' '#attribute-docs'`
- directive `//@ has foo/attribute.no_mangle.html '//h1' 'Attribute no_mangle'`
- directive `//@ has foo/attribute.no_mangle.html '//section[@id="main-content"]//div[@class="docblock"]//p' 'this is a test!'`
- directive `//@ has foo/index.html '//a/@href' '../foo/index.html'`
