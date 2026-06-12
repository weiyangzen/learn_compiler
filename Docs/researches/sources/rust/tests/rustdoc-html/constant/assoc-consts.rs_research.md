# Research: sources/rust/tests/rustdoc-html/constant/assoc-consts.rs

## Purpose
- Rustdoc HTML regression fixture focused on `assoc-consts`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/constant/assoc-consts.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 103 source lines.

## Important APIs/Data Structures
- `trait Foo`
- `const FOO`
- `const FOO_NO_DEFAULT`
- `const FOO_HIDDEN`
- `struct Bar`
- `const BAR`
- `const BAR_ESCAPED`
- `struct Baz`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[doc(hidden)]`
- test directive `//@ has assoc_consts/trait.Foo.html '//pre[@class="rust item-decl"]' \`
- test directive `//@ has - '//*[@id="associatedconstant.FOO"]' 'const FOO: usize'`
- test directive `//@ has - '//*[@id="associatedconstant.FOO_NO_DEFAULT"]' 'const FOO_NO_DEFAULT: bool'`
- test directive `//@ !hasraw - FOO_HIDDEN`
- test directive `//@ has assoc_consts/struct.Bar.html '//h3[@class="code-header"]' 'impl Foo for Bar'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `constant`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 36 compiletest/rustdoc directives
- directive `//@ has assoc_consts/trait.Foo.html '//pre[@class="rust item-decl"]' \`
- directive `//@ has - '//*[@id="associatedconstant.FOO"]' 'const FOO: usize'`
- directive `//@ has - '//*[@id="associatedconstant.FOO_NO_DEFAULT"]' 'const FOO_NO_DEFAULT: bool'`
- directive `//@ !hasraw - FOO_HIDDEN`
- directive `//@ has assoc_consts/struct.Bar.html '//h3[@class="code-header"]' 'impl Foo for Bar'`
