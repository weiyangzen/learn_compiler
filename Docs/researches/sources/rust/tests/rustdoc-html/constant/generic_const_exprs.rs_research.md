# Research: sources/rust/tests/rustdoc-html/constant/generic_const_exprs.rs

## Purpose
- Rustdoc HTML regression fixture focused on `generic_const_exprs`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/constant/generic_const_exprs.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 24 source lines.

## Important APIs/Data Structures
- `trait Foo`
- `const WIDTH`
- `fn arrayify`
- `impl Foo for T`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[allow(incomplete_features)]`
- attribute `#[feature(generic_const_exprs)]`
- attribute `#[crate_name = "foo"]`
- test directive `//@ has 'foo/trait.Foo.html'`
- test directive `//@ has - '//*[@id="tymethod.arrayify"]/*[@class="code-header"]' \`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `constant`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.

## Test/Build Signals
- contains 2 compiletest/rustdoc directives
- directive `//@ has 'foo/trait.Foo.html'`
- directive `//@ has - '//*[@id="tymethod.arrayify"]/*[@class="code-header"]' \`
