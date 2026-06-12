# Research: sources/rust/tests/rustdoc-html/attributes.rs

## Purpose
- Rustdoc HTML regression fixture focused on `attributes`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/attributes.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 94 source lines.

## Important APIs/Data Structures
- `fn f`
- `fn g`
- `fn escape_special`
- `fn escape_html`
- `fn example`
- `struct Repr`
- `macro_rules! macro_rule`
- `enum Enum`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- attribute `#[unsafe(no_mangle)]`
- attribute `#[repr(C, align(8))]`
- test directive `//@ edition: 2024`
- test directive `//@ only-linux`
- test directive `//@ has foo/fn.f.html '//*[@class="code-attribute"]' '#[unsafe(no_mangle)]'`
- test directive `//@ has foo/fn.g.html '//*[@class="code-attribute"]' '#[unsafe(export_name = "bar")]'`
- test directive `//@ has foo/fn.escape_special.html '//*[@class="code-attribute"]' \`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `attributes.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Unsafe or foreign-interface constructs make signatures and generated docs sensitive to ABI and safety rendering rules.

## Test/Build Signals
- contains 28 compiletest/rustdoc directives
- directive `//@ edition: 2024`
- directive `//@ only-linux`
- directive `//@ has foo/fn.f.html '//*[@class="code-attribute"]' '#[unsafe(no_mangle)]'`
- directive `//@ has foo/fn.g.html '//*[@class="code-attribute"]' '#[unsafe(export_name = "bar")]'`
- directive `//@ has foo/fn.escape_special.html '//*[@class="code-attribute"]' \`
- directive `//@ has foo/fn.escape_html.html '//*[@class="code-attribute"]' \`
- directive `//@ has foo/fn.example.html '//*[@class="code-attribute"]' '#[unsafe(link_section = ".text")]'`
