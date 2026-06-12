# Research: sources/rust/tests/rustdoc-html/display-hidden-items.rs

## Purpose
- Rustdoc HTML regression fixture focused on `display-hidden-items`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/display-hidden-items.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 84 source lines.

## Important APIs/Data Structures
- `trait TraitHidden`
- `trait Trait`
- `const BAR`
- `fn foo`
- `struct Struct`
- `fn new`
- `enum HiddenEnum`
- `enum Enum`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- attribute `#[doc(hidden)]`
- test directive `//@ compile-flags: -Z unstable-options --document-hidden-items`
- test directive `// ignore-tidy-linelength`
- test directive `//@ has 'foo/index.html'`
- test directive `//@ matches - '//dt[code]' 'pub extern crate .*hidden_core;.*👻'`
- test directive `//@ has - '//dt/code' 'pub extern crate core as hidden_core;'`
- test directive `//@ has - '//*[@id="reexport.hidden_reexport"]/span[@title="Hidden item"]' '👻'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `display-hidden-items.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Unsafe or foreign-interface constructs make signatures and generated docs sensitive to ABI and safety rendering rules.

## Test/Build Signals
- contains 34 compiletest/rustdoc directives
- directive `//@ compile-flags: -Z unstable-options --document-hidden-items`
- directive `// ignore-tidy-linelength`
- directive `//@ has 'foo/index.html'`
- directive `//@ matches - '//dt[code]' 'pub extern crate .*hidden_core;.*👻'`
- directive `//@ has - '//dt/code' 'pub extern crate core as hidden_core;'`
- directive `//@ has - '//*[@id="reexport.hidden_reexport"]/span[@title="Hidden item"]' '👻'`
- directive `//@ has - '//*[@id="reexport.hidden_reexport"]/code' 'pub use hidden::inside_hidden as hidden_reexport;'`
