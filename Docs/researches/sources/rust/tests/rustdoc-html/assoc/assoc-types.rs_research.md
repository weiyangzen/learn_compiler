# Research: sources/rust/tests/rustdoc-html/assoc/assoc-types.rs

## Purpose
- Rustdoc HTML regression fixture focused on `assoc-types`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/assoc/assoc-types.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 37 source lines.

## Important APIs/Data Structures
- `trait Index`
- `type Output`
- `fn index`
- `fn use_output`
- `trait Feed`
- `type Input`
- `fn use_input`
- `fn cmp_input`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_type="lib"]`
- test directive `//@ has assoc_types/trait.Index.html`
- test directive `//@ has - '//*[@id="associatedtype.Output"]//h4[@class="code-header"]' 'type Output: ?Sized'`
- test directive `//@ has - '//*[@id="tymethod.index"]//h4[@class="code-header"]' \`
- test directive `//@ has - '//*[@id="tymethod.index"]//h4[@class="code-header"]//a[@href="trait.Index.html#associatedtype.Output"]' \`
- test directive `//@ has assoc_types/fn.use_output.html`
- test directive `//@ has - '//pre[@class="rust item-decl"]' '-> &T::Output'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `assoc`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 13 compiletest/rustdoc directives
- directive `//@ has assoc_types/trait.Index.html`
- directive `//@ has - '//*[@id="associatedtype.Output"]//h4[@class="code-header"]' 'type Output: ?Sized'`
- directive `//@ has - '//*[@id="tymethod.index"]//h4[@class="code-header"]' \`
- directive `//@ has - '//*[@id="tymethod.index"]//h4[@class="code-header"]//a[@href="trait.Index.html#associatedtype.Output"]' \`
- directive `//@ has assoc_types/fn.use_output.html`
- directive `//@ has - '//pre[@class="rust item-decl"]' '-> &T::Output'`
- directive `//@ has - '//pre[@class="rust item-decl"]//a[@href="trait.Index.html#associatedtype.Output"]' 'Output'`
