# Research: sources/rust/tests/rustdoc-html/const-generics/generic_const_exprs.rs

## Purpose
- Rustdoc HTML regression fixture focused on `generic_const_exprs`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/const-generics/generic_const_exprs.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 7 source lines.

## Important APIs/Data Structures
- `struct Ice`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- attribute `#[feature(generic_const_exprs)]`
- attribute `#[allow(incomplete_features)]`
- test directive `//@ has foo/struct.Ice.html '//pre[@class="rust item-decl"]' \`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `const-generics`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.

## Test/Build Signals
- contains 1 compiletest/rustdoc directive
- directive `//@ has foo/struct.Ice.html '//pre[@class="rust item-decl"]' \`
