# Research: sources/rust/tests/rustdoc-html/constant/hide-complex-unevaluated-const-arguments.rs

## Purpose
- Rustdoc HTML regression fixture focused on `hide-complex-unevaluated-const-arguments`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/constant/hide-complex-unevaluated-const-arguments.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 91 source lines.

## Important APIs/Data Structures
- `trait Stage`
- `const ABSTRACT`
- `const ARRAY1`
- `const VERBOSE`
- `const PATH`
- `const fn`
- `trait Helper`
- `const OUT`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- `use std::marker::ConstParamTy;`
- attribute `#[feature(const_trait_impl, generic_const_exprs, adt_const_params, generic_const_items)]`
- attribute `#[allow(incomplete_features)]`
- test directive `//@ has hide_complex_unevaluated_const_arguments/trait.Stage.html`
- test directive `//@ has - '//*[@id="associatedconstant.ARRAY1"]' \`
- test directive `//@ has - '//*[@id="associatedconstant.VERBOSE"]' \`
- test directive `//@ has - '//*[@id="associatedconstant.PATH"]' \`
- test directive `//@ has hide_complex_unevaluated_const_arguments/trait.Sub.html \`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `constant`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.

## Test/Build Signals
- contains 5 compiletest/rustdoc directives
- directive `//@ has hide_complex_unevaluated_const_arguments/trait.Stage.html`
- directive `//@ has - '//*[@id="associatedconstant.ARRAY1"]' \`
- directive `//@ has - '//*[@id="associatedconstant.VERBOSE"]' \`
- directive `//@ has - '//*[@id="associatedconstant.PATH"]' \`
- directive `//@ has hide_complex_unevaluated_const_arguments/trait.Sub.html \`
