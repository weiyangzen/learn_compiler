# Research: sources/rust/tests/rustdoc-html/bad-codeblock-syntax.rs

## Purpose
- Rustdoc HTML regression fixture focused on `bad-codeblock-syntax`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/bad-codeblock-syntax.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 44 source lines.

## Important APIs/Data Structures
- `fn foo`
- `fn bar`
- `fn quux`
- `fn ok`
- `fn escape`
- `fn unterminated`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[allow(rustdoc::invalid_rust_codeblocks)]`
- test directive `//@ has bad_codeblock_syntax/fn.foo.html`
- test directive `//@ has - '//*[@class="docblock"]' '\_'`
- test directive `//@ has bad_codeblock_syntax/fn.bar.html`
- test directive `//@ has - '//*[@class="docblock"]' '\`baz::foobar\`'`
- test directive `//@ has bad_codeblock_syntax/fn.quux.html`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `bad-codeblock-syntax.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 12 compiletest/rustdoc directives
- directive `//@ has bad_codeblock_syntax/fn.foo.html`
- directive `//@ has - '//*[@class="docblock"]' '\_'`
- directive `//@ has bad_codeblock_syntax/fn.bar.html`
- directive `//@ has - '//*[@class="docblock"]' '\`baz::foobar\`'`
- directive `//@ has bad_codeblock_syntax/fn.quux.html`
- directive `//@ has bad_codeblock_syntax/fn.ok.html`
