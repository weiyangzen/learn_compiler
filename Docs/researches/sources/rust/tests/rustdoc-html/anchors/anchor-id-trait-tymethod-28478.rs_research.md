# Research: sources/rust/tests/rustdoc-html/anchors/anchor-id-trait-tymethod-28478.rs

## Purpose
- Rustdoc HTML regression fixture focused on `anchor-id-trait-tymethod-28478`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/anchors/anchor-id-trait-tymethod-28478.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 34 source lines.

## Important APIs/Data Structures
- `trait Bar`
- `type Bar`
- `const Baz`
- `fn bar`
- `fn baz`
- `struct Foo`
- `fn foo`
- `impl Foo`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name="issue_28478"]`
- attribute `#[feature(associated_type_defaults)]`
- test directive `//@ has issue_28478/trait.Bar.html`
- test directive `//@ has - '//*[@id="associatedtype.Bar"]' 'type Bar = ()'`
- test directive `//@ has - '//*[@href="#associatedtype.Bar"]' 'Bar'`
- test directive `//@ has - '//*[@id="associatedconstant.Baz"]' 'const Baz: usize'`
- test directive `//@ has - '//*[@href="#associatedconstant.Baz"]' 'Baz'`
- test directive `//@ has - '//*[@id="tymethod.bar"]' 'fn bar'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `anchors`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.

## Test/Build Signals
- contains 13 compiletest/rustdoc directives
- directive `//@ has issue_28478/trait.Bar.html`
- directive `//@ has - '//*[@id="associatedtype.Bar"]' 'type Bar = ()'`
- directive `//@ has - '//*[@href="#associatedtype.Bar"]' 'Bar'`
- directive `//@ has - '//*[@id="associatedconstant.Baz"]' 'const Baz: usize'`
- directive `//@ has - '//*[@href="#associatedconstant.Baz"]' 'Baz'`
- directive `//@ has - '//*[@id="tymethod.bar"]' 'fn bar'`
- directive `//@ has - '//*[@id="method.baz"]' 'fn baz'`
