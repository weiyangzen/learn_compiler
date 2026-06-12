# Research: sources/rust/tests/rustdoc-html/assoc/assoc-type-bindings-20646.rs

## Purpose
- Rustdoc HTML regression fixture focused on `assoc-type-bindings-20646`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/assoc/assoc-type-bindings-20646.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 27 source lines.

## Important APIs/Data Structures
- `trait Trait`
- `type Output`
- `fn fun`
- `mod reexport`
- `extern crate issue_20646`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- `extern crate issue_20646;`
- attribute `#[crate_name="issue_20646"]`
- test directive `//@ aux-build:issue-20646.rs`
- test directive `//@ ignore-cross-compile`
- test directive `//@ has issue_20646/trait.Trait.html \`
- test directive `//@ has issue_20646/fn.fun.html \`
- test directive `//@ has issue_20646/reexport/trait.Trait.html \`
- test directive `//@ has issue_20646/reexport/fn.fun.html \`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `assoc`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Unsafe or foreign-interface constructs make signatures and generated docs sensitive to ABI and safety rendering rules.

## Test/Build Signals
- contains 6 compiletest/rustdoc directives
- directive `//@ aux-build:issue-20646.rs`
- directive `//@ ignore-cross-compile`
- directive `//@ has issue_20646/trait.Trait.html \`
- directive `//@ has issue_20646/fn.fun.html \`
- directive `//@ has issue_20646/reexport/trait.Trait.html \`
- directive `//@ has issue_20646/reexport/fn.fun.html \`
