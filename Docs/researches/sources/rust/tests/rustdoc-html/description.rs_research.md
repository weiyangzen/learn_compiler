# Research: sources/rust/tests/rustdoc-html/description.rs

## Purpose
- Rustdoc HTML regression fixture focused on `description`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/description.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 31 source lines.

## Important APIs/Data Structures
- `mod foo_mod`
- `struct __Thing`
- `fn foo_fn`
- `fn bar_fn`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- attribute `#[allow(rustdoc::redundant_explicit_links)]`
- attribute `#[allow(rustdoc::broken_intra_doc_links)]`
- test directive `//@ has 'foo/index.html' '//meta[@name="description"]/@content' \`
- test directive `//@ !has - '//meta[@name="description"]/@content' 'should not show up'`
- test directive `//@ has 'foo/foo_mod/index.html' '//meta[@name="description"]/@content' \`
- test directive `//@ !has - '//meta[@name="description"]/@content' 'Second paragraph'`
- test directive `//@ has 'foo/fn.foo_fn.html' '//meta[@name="description"]/@content' \`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `description.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 6 compiletest/rustdoc directives
- directive `//@ has 'foo/index.html' '//meta[@name="description"]/@content' \`
- directive `//@ !has - '//meta[@name="description"]/@content' 'should not show up'`
- directive `//@ has 'foo/foo_mod/index.html' '//meta[@name="description"]/@content' \`
- directive `//@ !has - '//meta[@name="description"]/@content' 'Second paragraph'`
- directive `//@ has 'foo/fn.foo_fn.html' '//meta[@name="description"]/@content' \`
- directive `//@ has 'foo/fn.bar_fn.html' '//meta[@name="description"]/@content' \`
