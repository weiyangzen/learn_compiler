# Research: sources/rust/tests/rustdoc-html/assoc/assoc-fns.rs

## Purpose
- Rustdoc HTML regression fixture focused on `assoc-fns`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/assoc/assoc-fns.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 13 source lines.

## Important APIs/Data Structures
- `trait Trait`
- `fn required`
- `fn provided`
- `fn params_are_unnamed`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- test directive `//@ has assoc_fns/trait.Trait.html`
- test directive `//@ has - '//*[@id="tymethod.required"]' 'fn required(first: i32, second: &str)'`
- test directive `//@ has - '//*[@id="method.provided"]' 'fn provided(only: ())'`
- test directive `//@ has - '//*[@id="tymethod.params_are_unnamed"]' 'fn params_are_unnamed(_: i32, _: u32)'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `assoc`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 4 compiletest/rustdoc directives
- directive `//@ has assoc_fns/trait.Trait.html`
- directive `//@ has - '//*[@id="tymethod.required"]' 'fn required(first: i32, second: &str)'`
- directive `//@ has - '//*[@id="method.provided"]' 'fn provided(only: ())'`
- directive `//@ has - '//*[@id="tymethod.params_are_unnamed"]' 'fn params_are_unnamed(_: i32, _: u32)'`
