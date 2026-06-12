# Research: sources/rust/tests/rustdoc-html/constant/const-trait-and-impl-methods.rs

## Purpose
- Rustdoc HTML regression fixture focused on `const-trait-and-impl-methods`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/constant/const-trait-and-impl-methods.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 34 source lines.

## Important APIs/Data Structures
- `const trait`
- `fn required`
- `fn defaulted`
- `struct ConstImpl`
- `struct NonConstImpl`
- `impl const Tr for ConstImpl`
- `impl Tr for NonConstImpl`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- attribute `#[feature(const_trait_impl)]`
- test directive `//@ has foo/trait.Tr.html`
- test directive `//@ has - '//*[@id="tymethod.required"]' 'fn required()'`
- test directive `//@ !has - '//*[@id="tymethod.required"]' 'const'`
- test directive `//@ has - '//*[@id="method.defaulted"]' 'fn defaulted()'`
- test directive `//@ !has - '//*[@id="method.defaulted"]' 'const'`
- test directive `//@ has foo/struct.ConstImpl.html`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `constant`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.

## Test/Build Signals
- contains 15 compiletest/rustdoc directives
- directive `//@ has foo/trait.Tr.html`
- directive `//@ has - '//*[@id="tymethod.required"]' 'fn required()'`
- directive `//@ !has - '//*[@id="tymethod.required"]' 'const'`
- directive `//@ has - '//*[@id="method.defaulted"]' 'fn defaulted()'`
- directive `//@ !has - '//*[@id="method.defaulted"]' 'const'`
- directive `//@ has foo/struct.ConstImpl.html`
- directive `//@ has - '//*[@id="method.required"]' 'fn required()'`
