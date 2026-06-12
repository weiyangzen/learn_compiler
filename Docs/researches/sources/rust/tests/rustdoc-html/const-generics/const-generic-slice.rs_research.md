# Research: sources/rust/tests/rustdoc-html/const-generics/const-generic-slice.rs

## Purpose
- Rustdoc HTML regression fixture focused on `const-generic-slice`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/const-generics/const-generic-slice.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 11 source lines.

## Important APIs/Data Structures
- `trait Array`
- `type Item`
- `impl Array for [T; N]`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- test directive `//@ has foo/trait.Array.html`
- test directive `//@ has - '//*[@class="impl"]' 'impl<T, const N: usize> Array for [T; N]'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `const-generics`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 2 compiletest/rustdoc directives
- directive `//@ has foo/trait.Array.html`
- directive `//@ has - '//*[@class="impl"]' 'impl<T, const N: usize> Array for [T; N]'`
