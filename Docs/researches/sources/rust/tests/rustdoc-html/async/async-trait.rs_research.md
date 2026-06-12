# Research: sources/rust/tests/rustdoc-html/async/async-trait.rs

## Purpose
- Rustdoc HTML regression fixture focused on `async-trait`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/async/async-trait.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 15 source lines.

## Important APIs/Data Structures
- `struct Oink`
- `fn woof`
- `impl async_trait_dep::Meow for Oink`
- `extern crate async_trait_dep`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- `extern crate async_trait_dep;`
- attribute `#[allow(incomplete_features)]`
- test directive `//@ aux-build:async-trait-dep.rs`
- test directive `//@ edition:2021`
- test directive `//@ has 'async_trait/struct.Oink.html' '//h4[@class="code-header"]' "async fn woof()"`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `async`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Unsafe or foreign-interface constructs make signatures and generated docs sensitive to ABI and safety rendering rules.

## Test/Build Signals
- contains 3 compiletest/rustdoc directives
- directive `//@ aux-build:async-trait-dep.rs`
- directive `//@ edition:2021`
- directive `//@ has 'async_trait/struct.Oink.html' '//h4[@class="code-header"]' "async fn woof()"`
