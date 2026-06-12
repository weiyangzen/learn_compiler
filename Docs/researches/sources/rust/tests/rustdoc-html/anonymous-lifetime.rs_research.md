# Research: sources/rust/tests/rustdoc-html/anonymous-lifetime.rs

## Purpose
- Rustdoc HTML regression fixture focused on `anonymous-lifetime`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/anonymous-lifetime.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 28 source lines.

## Important APIs/Data Structures
- `trait Stream`
- `type Item`
- `fn poll_next`
- `fn size_hint`
- `impl Stream for &mut S`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- `use std::pin::Pin;`
- `use std::task::Poll;`
- attribute `#[crate_name = "foo"]`
- test directive `//@ has 'foo/trait.Stream.html'`
- test directive `//@ has - '//*[@class="code-header"]' 'impl<S: ?Sized + Stream + Unpin> Stream for &mut S'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `anonymous-lifetime.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 2 compiletest/rustdoc directives
- directive `//@ has 'foo/trait.Stream.html'`
- directive `//@ has - '//*[@class="code-header"]' 'impl<S: ?Sized + Stream + Unpin> Stream for &mut S'`
