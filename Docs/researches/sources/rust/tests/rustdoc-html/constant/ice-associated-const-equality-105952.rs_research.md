# Research: sources/rust/tests/rustdoc-html/constant/ice-associated-const-equality-105952.rs

## Purpose
- Rustdoc HTML regression fixture focused on `ice-associated-const-equality-105952`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/constant/ice-associated-const-equality-105952.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 19 source lines.

## Important APIs/Data Structures
- `enum ParseMode`
- `trait Parse`
- `type const`
- `trait RenderRaw`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- `use std::marker::ConstParamTy;`
- attribute `#[crate_name = "foo"]`
- attribute `#[feature(min_generic_const_args, adt_const_params)]`
- attribute `#[expect(incomplete_features)]`
- test directive `//@ hasraw foo/trait.RenderRaw.html 'impl'`
- test directive `//@ hasraw foo/trait.RenderRaw.html 'ParseMode::Raw'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `constant`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.

## Test/Build Signals
- contains 2 compiletest/rustdoc directives
- directive `//@ hasraw foo/trait.RenderRaw.html 'impl'`
- directive `//@ hasraw foo/trait.RenderRaw.html 'ParseMode::Raw'`
