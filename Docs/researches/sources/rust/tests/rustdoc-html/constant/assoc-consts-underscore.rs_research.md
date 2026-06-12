# Research: sources/rust/tests/rustdoc-html/constant/assoc-consts-underscore.rs

## Purpose
- Rustdoc HTML regression fixture focused on `assoc-consts-underscore`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/constant/assoc-consts-underscore.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 30 source lines.

## Important APIs/Data Structures
- `struct Struct`
- `trait Trait`
- `const REQUIRED`
- `const OPTIONAL`
- `const INHERENT`
- `impl Trait for Struct`
- `impl Struct`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- test directive `//@ has assoc_consts_underscore/trait.Trait.html '//pre[@class="rust item-decl"]' \`
- test directive `//@ !has - '//*[@id="associatedconstant.REQUIRED"]' 'const REQUIRED: Struct = _'`
- test directive `//@ has - '//*[@id="associatedconstant.REQUIRED"]' 'const REQUIRED: Struct'`
- test directive `//@ has - '//pre[@class="rust item-decl"]' 'const OPTIONAL: Struct = _;'`
- test directive `//@ has - '//*[@id="associatedconstant.OPTIONAL"]' 'const OPTIONAL: Struct = _'`
- test directive `//@ !has assoc_consts_underscore/struct.Struct.html '//*[@id="associatedconstant.REQUIRED"]' \`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `constant`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 11 compiletest/rustdoc directives
- directive `//@ has assoc_consts_underscore/trait.Trait.html '//pre[@class="rust item-decl"]' \`
- directive `//@ !has - '//*[@id="associatedconstant.REQUIRED"]' 'const REQUIRED: Struct = _'`
- directive `//@ has - '//*[@id="associatedconstant.REQUIRED"]' 'const REQUIRED: Struct'`
- directive `//@ has - '//pre[@class="rust item-decl"]' 'const OPTIONAL: Struct = _;'`
- directive `//@ has - '//*[@id="associatedconstant.OPTIONAL"]' 'const OPTIONAL: Struct = _'`
- directive `//@ !has assoc_consts_underscore/struct.Struct.html '//*[@id="associatedconstant.REQUIRED"]' \`
