# Research: sources/rust/tests/rustdoc-html/anchors/anchors.rs

## Purpose
- Rustdoc HTML regression fixture focused on `anchors`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/anchors/anchors.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 49 source lines.

## Important APIs/Data Structures
- `struct Foo`
- `trait Bar`
- `type T`
- `const YOLO`
- `fn foo`
- `fn bar`
- `const X`
- `type Y`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[feature(inherent_associated_types)]`
- attribute `#[allow(incomplete_features)]`
- attribute `#[crate_name = "foo"]`
- test directive `//@ has 'foo/trait.Bar.html'`
- test directive `//@ snapshot no_type_anchor - '//*[@id="associatedtype.T"]'`
- test directive `//@ snapshot no_const_anchor - '//*[@id="associatedconstant.YOLO"]'`
- test directive `//@ snapshot no_tymethod_anchor - '//*[@id="tymethod.foo"]'`
- test directive `//@ snapshot no_trait_method_anchor - '//*[@id="method.bar"]'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `anchors`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.

## Test/Build Signals
- contains 13 compiletest/rustdoc directives
- directive `//@ has 'foo/trait.Bar.html'`
- directive `//@ snapshot no_type_anchor - '//*[@id="associatedtype.T"]'`
- directive `//@ snapshot no_const_anchor - '//*[@id="associatedconstant.YOLO"]'`
- directive `//@ snapshot no_tymethod_anchor - '//*[@id="tymethod.foo"]'`
- directive `//@ snapshot no_trait_method_anchor - '//*[@id="method.bar"]'`
- directive `//@ has 'foo/struct.Foo.html'`
- directive `//@ has - '//*[@id="associatedtype.T"]/a[@class="anchor"]' ''`
