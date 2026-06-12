# Research: sources/rust/tests/rustdoc-html/constant/hide-complex-unevaluated-consts.rs

## Purpose
- Rustdoc HTML regression fixture focused on `hide-complex-unevaluated-consts`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/constant/hide-complex-unevaluated-consts.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 71 source lines.

## Important APIs/Data Structures
- `trait Container`
- `const ABSTRACT`
- `const STRUCT0`
- `const STRUCT1`
- `const STRUCT2`
- `const MATCH0`
- `const MATCH1`
- `const ARITH_OPS`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- test directive `//@ has hide_complex_unevaluated_consts/trait.Container.html`
- test directive `//@ has - '//*[@id="associatedconstant.STRUCT0"]' \`
- test directive `//@ has - '//*[@id="associatedconstant.STRUCT1"]' \`
- test directive `//@ has - '//*[@id="associatedconstant.STRUCT2"]' \`
- test directive `//@ has - '//*[@id="associatedconstant.MATCH0"]' \`
- test directive `//@ has - '//*[@id="associatedconstant.MATCH1"]' \`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `constant`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 7 compiletest/rustdoc directives
- directive `//@ has hide_complex_unevaluated_consts/trait.Container.html`
- directive `//@ has - '//*[@id="associatedconstant.STRUCT0"]' \`
- directive `//@ has - '//*[@id="associatedconstant.STRUCT1"]' \`
- directive `//@ has - '//*[@id="associatedconstant.STRUCT2"]' \`
- directive `//@ has - '//*[@id="associatedconstant.MATCH0"]' \`
- directive `//@ has - '//*[@id="associatedconstant.MATCH1"]' \`
- directive `//@ has - '//*[@id="associatedconstant.ARITH_OPS"]' \`
