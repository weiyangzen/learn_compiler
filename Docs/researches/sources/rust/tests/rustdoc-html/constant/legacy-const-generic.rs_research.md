# Research: sources/rust/tests/rustdoc-html/constant/legacy-const-generic.rs

## Purpose
- Rustdoc HTML regression fixture focused on `legacy-const-generic`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/constant/legacy-const-generic.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 16 source lines.

## Important APIs/Data Structures
- `fn foo`
- `fn bar`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- attribute `#[feature(rustc_attrs)]`
- test directive `//@ has 'foo/fn.foo.html'`
- test directive `//@ has - '//pre[@class="rust item-decl"]' 'fn foo(x: usize, const Y: usize, z: usize) -> [usize; 3]'`
- test directive `//@ has 'foo/fn.bar.html'`
- test directive `//@ has - '//pre[@class="rust item-decl"]' 'fn bar(x: usize, const Y: usize, const Z: usize) -> [usize; 3]'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `constant`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.

## Test/Build Signals
- contains 4 compiletest/rustdoc directives
- directive `//@ has 'foo/fn.foo.html'`
- directive `//@ has - '//pre[@class="rust item-decl"]' 'fn foo(x: usize, const Y: usize, z: usize) -> [usize; 3]'`
- directive `//@ has 'foo/fn.bar.html'`
- directive `//@ has - '//pre[@class="rust item-decl"]' 'fn bar(x: usize, const Y: usize, const Z: usize) -> [usize; 3]'`
