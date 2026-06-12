# Research: sources/rust/tests/rustdoc-html/assoc/cross-crate-hidden-assoc-trait-items.rs

## Purpose
- Rustdoc HTML regression fixture focused on `cross-crate-hidden-assoc-trait-items`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/assoc/cross-crate-hidden-assoc-trait-items.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 23 source lines.

## Important APIs/Data Structures
- `pub use dependency::{Tr, Ty};`

## Control Flow
- `// visible items instead and assert that there are *exactly two* associated items`
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "dependent"]`
- test directive `//@ edition:2021`
- test directive `//@ aux-crate:dependency=cross-crate-hidden-assoc-trait-items.rs`
- test directive `//@ has dependent/struct.Ty.html`
- test directive `//@ has - '//*[@id="associatedtype.VisibleAssoc"]' 'type VisibleAssoc = ()'`
- test directive `//@ has - '//*[@id="associatedconstant.VISIBLE_ASSOC"]' 'const VISIBLE_ASSOC: ()'`
- test directive `//@ count - '//*[@class="impl-items"]/section' 2`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `assoc`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 10 compiletest/rustdoc directives
- directive `//@ edition:2021`
- directive `//@ aux-crate:dependency=cross-crate-hidden-assoc-trait-items.rs`
- directive `//@ has dependent/struct.Ty.html`
- directive `//@ has - '//*[@id="associatedtype.VisibleAssoc"]' 'type VisibleAssoc = ()'`
- directive `//@ has - '//*[@id="associatedconstant.VISIBLE_ASSOC"]' 'const VISIBLE_ASSOC: ()'`
- directive `//@ count - '//*[@class="impl-items"]/section' 2`
- directive `//@ has dependent/trait.Tr.html`
