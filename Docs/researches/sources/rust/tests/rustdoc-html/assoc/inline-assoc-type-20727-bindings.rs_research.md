# Research: sources/rust/tests/rustdoc-html/assoc/inline-assoc-type-20727-bindings.rs

## Purpose
- Rustdoc HTML regression fixture focused on `inline-assoc-type-20727-bindings`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/assoc/inline-assoc-type-20727-bindings.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 25 source lines.

## Important APIs/Data Structures
- `trait Add`
- `type Output`
- `fn add`
- `mod reexport`
- `extern crate issue_20727`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- `extern crate issue_20727;`
- attribute `#[crate_name="issue_20727_2"]`
- test directive `//@ aux-build:issue-20727.rs`
- test directive `//@ ignore-cross-compile`
- test directive `//@ has issue_20727_2/trait.Add.html`
- test directive `//@ has - '//pre[@class="rust item-decl"]' 'trait Add<RHS = Self> {'`
- test directive `//@ has - '//pre[@class="rust item-decl"]' 'type Output;'`
- test directive `//@ has - '//pre[@class="rust item-decl"]' 'fn add(self, rhs: RHS) -> Self::Output;'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `assoc`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Unsafe or foreign-interface constructs make signatures and generated docs sensitive to ABI and safety rendering rules.

## Test/Build Signals
- contains 10 compiletest/rustdoc directives
- directive `//@ aux-build:issue-20727.rs`
- directive `//@ ignore-cross-compile`
- directive `//@ has issue_20727_2/trait.Add.html`
- directive `//@ has - '//pre[@class="rust item-decl"]' 'trait Add<RHS = Self> {'`
- directive `//@ has - '//pre[@class="rust item-decl"]' 'type Output;'`
- directive `//@ has - '//pre[@class="rust item-decl"]' 'fn add(self, rhs: RHS) -> Self::Output;'`
- directive `//@ has issue_20727_2/reexport/trait.Add.html`
