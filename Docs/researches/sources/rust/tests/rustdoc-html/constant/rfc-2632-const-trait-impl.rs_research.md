# Research: sources/rust/tests/rustdoc-html/constant/rfc-2632-const-trait-impl.rs

## Purpose
- Rustdoc HTML regression fixture focused on `rfc-2632-const-trait-impl`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/constant/rfc-2632-const-trait-impl.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 72 source lines.

## Important APIs/Data Structures
- `struct S`
- `const trait`
- `fn a`
- `const fn`
- `impl const Tr<T> for T where Option<T>: /* [const] */ Fn() /* + [const] Destruct */,`
- `impl S<T>`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- `use std::marker::Destruct;`
- attribute `#[feature(const_trait_impl)]`
- attribute `#[crate_name = "foo"]`
- test directive `//@ !has foo/trait.Tr.html '//pre[@class="rust item-decl"]/code/a[@class="trait"]' '[const]'`
- test directive `//@ has - '//pre[@class="rust item-decl"]/code/a[@class="trait"]' 'Fn'`
- test directive `//@ !has - '//pre[@class="rust item-decl"]/code/span[@class="where"]' '[const]'`
- test directive `//@ has - '//pre[@class="rust item-decl"]/code/span[@class="where"]' ': Fn'`
- test directive `//@ !has - '//section[@id="method.a"]/h4[@class="code-header"]' '[const]'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `constant`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.

## Test/Build Signals
- contains 21 compiletest/rustdoc directives
- directive `//@ !has foo/trait.Tr.html '//pre[@class="rust item-decl"]/code/a[@class="trait"]' '[const]'`
- directive `//@ has - '//pre[@class="rust item-decl"]/code/a[@class="trait"]' 'Fn'`
- directive `//@ !has - '//pre[@class="rust item-decl"]/code/span[@class="where"]' '[const]'`
- directive `//@ has - '//pre[@class="rust item-decl"]/code/span[@class="where"]' ': Fn'`
- directive `//@ !has - '//section[@id="method.a"]/h4[@class="code-header"]' '[const]'`
- directive `//@ has - '//section[@id="method.a"]/h4[@class="code-header"]/a[@class="trait"]' 'Fn'`
- directive `//@ !has - '//section[@id="method.a"]/h4[@class="code-header"]/span[@class="where"]' '[const]'`
