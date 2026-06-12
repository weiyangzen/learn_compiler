# Research: sources/rust/tests/rustdoc-html/constant/generic-const-items.rs

## Purpose
- Rustdoc HTML regression fixture focused on `generic-const-items`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/constant/generic-const-items.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 38 source lines.

## Important APIs/Data Structures
- `const K`
- `trait Trait`
- `const C`
- `struct Implementor`
- `impl Trait<str> for Implementor`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[feature(generic_const_items)]`
- attribute `#[allow(incomplete_features)]`
- test directive `//@ has 'generic_const_items/constant.K.html'`
- test directive `//@ has - '//*[@class="rust item-decl"]//code' \`
- test directive `//@ has generic_const_items/trait.Trait.html`
- test directive `//@ has - '//*[@id="associatedconstant.C"]' \`
- test directive `//@ has generic_const_items/struct.Implementor.html`
- test directive `//@ has - '//h3[@class="code-header"]' 'impl Trait<str> for Implementor'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `constant`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.

## Test/Build Signals
- contains 7 compiletest/rustdoc directives
- directive `//@ has 'generic_const_items/constant.K.html'`
- directive `//@ has - '//*[@class="rust item-decl"]//code' \`
- directive `//@ has generic_const_items/trait.Trait.html`
- directive `//@ has - '//*[@id="associatedconstant.C"]' \`
- directive `//@ has generic_const_items/struct.Implementor.html`
- directive `//@ has - '//h3[@class="code-header"]' 'impl Trait<str> for Implementor'`
