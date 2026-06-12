# Research: sources/rust/tests/rustdoc-html/anon-fn-params.rs

## Purpose
- Rustdoc HTML regression fixture focused on `anon-fn-params`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/anon-fn-params.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 25 source lines.

## Important APIs/Data Structures
- `trait Trait`
- `fn required`
- `fn provided`
- `extern crate ext_anon_fn_params`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- `extern crate ext_anon_fn_params;`
- test directive `//@ edition: 2015`
- test directive `//@ has anon_fn_params/trait.Trait.html`
- test directive `//@ has - '//*[@id="tymethod.required"]' 'fn required(_: Option<i32>, _: impl Fn(&str) -> bool)'`
- test directive `//@ has - '//*[@id="method.provided"]' 'fn provided(_: [i32; 2])'`
- test directive `//@ aux-build: ext-anon-fn-params.rs`
- test directive `//@ has anon_fn_params/trait.ExtTrait.html`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `anon-fn-params.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Unsafe or foreign-interface constructs make signatures and generated docs sensitive to ABI and safety rendering rules.

## Test/Build Signals
- contains 8 compiletest/rustdoc directives
- directive `//@ edition: 2015`
- directive `//@ has anon_fn_params/trait.Trait.html`
- directive `//@ has - '//*[@id="tymethod.required"]' 'fn required(_: Option<i32>, _: impl Fn(&str) -> bool)'`
- directive `//@ has - '//*[@id="method.provided"]' 'fn provided(_: [i32; 2])'`
- directive `//@ aux-build: ext-anon-fn-params.rs`
- directive `//@ has anon_fn_params/trait.ExtTrait.html`
