# Research: sources/rust/tests/rustdoc-html/attributes-2021-edition.rs

## Purpose
- Rustdoc HTML regression fixture focused on `attributes-2021-edition`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/attributes-2021-edition.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 14 source lines.

## Important APIs/Data Structures
- `fn f`
- `fn g`
- `fn example`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- attribute `#[no_mangle]`
- test directive `//@ edition: 2021`
- test directive `//@ has foo/fn.f.html '//pre[@class="rust item-decl"]' '#[unsafe(no_mangle)]'`
- test directive `//@ has foo/fn.g.html '//pre[@class="rust item-decl"]' '#[unsafe(export_name = "bar")]'`
- test directive `//@ has foo/fn.example.html '//pre[@class="rust item-decl"]' '#[unsafe(link_section = "__TEXT,__text")]'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `attributes-2021-edition.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Unsafe or foreign-interface constructs make signatures and generated docs sensitive to ABI and safety rendering rules.

## Test/Build Signals
- contains 4 compiletest/rustdoc directives
- directive `//@ edition: 2021`
- directive `//@ has foo/fn.f.html '//pre[@class="rust item-decl"]' '#[unsafe(no_mangle)]'`
- directive `//@ has foo/fn.g.html '//pre[@class="rust item-decl"]' '#[unsafe(export_name = "bar")]'`
- directive `//@ has foo/fn.example.html '//pre[@class="rust item-decl"]' '#[unsafe(link_section = "__TEXT,__text")]'`
