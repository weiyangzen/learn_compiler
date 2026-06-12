# Research: sources/rust/tests/rustdoc-html/anchors/disambiguate-anchors-header-29449.rs

## Purpose
- Rustdoc HTML regression fixture focused on `disambiguate-anchors-header-29449`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/anchors/disambiguate-anchors-header-29449.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 28 source lines.

## Important APIs/Data Structures
- `struct Foo`
- `fn bar`
- `fn bar_1`
- `fn bar_2`
- `impl Foo`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name="issue_29449"]`
- test directive `//@ has issue_29449/struct.Foo.html`
- test directive `//@ has - '//*[@id="examples"]' 'Examples'`
- test directive `//@ has - '//*[@id="examples"]/a[@href="#examples"]' '§'`
- test directive `//@ has - '//*[@id="panics"]' 'Panics'`
- test directive `//@ has - '//*[@id="panics"]/a[@href="#panics"]' '§'`
- test directive `//@ has - '//*[@id="examples-1"]' 'Examples'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `anchors`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 11 compiletest/rustdoc directives
- directive `//@ has issue_29449/struct.Foo.html`
- directive `//@ has - '//*[@id="examples"]' 'Examples'`
- directive `//@ has - '//*[@id="examples"]/a[@href="#examples"]' '§'`
- directive `//@ has - '//*[@id="panics"]' 'Panics'`
- directive `//@ has - '//*[@id="panics"]/a[@href="#panics"]' '§'`
- directive `//@ has - '//*[@id="examples-1"]' 'Examples'`
- directive `//@ has - '//*[@id="examples-1"]/a[@href="#examples-1"]' '§'`
