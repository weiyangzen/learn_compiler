# Research: sources/rust/compiler/rustc_resolve/src/rustdoc/tests.rs

## Purpose

`rustdoc/tests.rs` contains focused unit tests for source-span recovery in `rustc_resolve::rustdoc`. The tests exercise `source_span_for_markdown_range_inner` on raw `#[doc = "..."]` fragments where markdown byte ranges must map precisely back into the original source string literal.

## Important APIs and Data Structures

- `filename` converts a test path into a `FileName::Real` using a `SourceMap` and its path mapping.
- `SourceMap::new` and `new_source_file` create synthetic source files for span lookups.
- `DocFragment` is constructed manually with raw doc spans, placeholder doc text, zero indentation, no `item_id`, and `from_expansion: false`.
- `source_span_for_markdown_range_inner` is the function under test.
- `BytePos` assertions check the exact low and high byte positions of the returned span.

## Control Flow

Each test creates an empty-path-mapping `SourceMap`, inserts one artificial `foo.rs` source file containing a raw doc attribute, calls `source_span_for_markdown_range_inner` with the markdown text and markdown byte range, unwraps the returned span, and asserts byte offsets.

`single_backtick` verifies that a one-byte raw doc string containing a backtick maps to the interior byte range of the string literal. `utf8` is a regression test for a three-byte warning sign character; it verifies that markdown byte ranges, not character counts, are used for span construction.

## Dependencies

The tests depend only on the parent `rustdoc` module and `rustc_span` source-map utilities. They use `DocFragmentKind::Raw(DUMMY_SP)` to model a raw doc attribute value and do not involve the full resolver pipeline.

## Integration Points

These tests guard span behavior used by rustdoc and clippy diagnostics that point at markdown content inside raw doc attributes. They are compiled as part of the `rustc_resolve` test configuration through the `#[cfg(test)] mod tests;` declaration in `rustdoc.rs`.

## Risks

The expected byte positions are tightly coupled to the string literal layout in the synthetic source. If `SourceMap`, raw doc attribute spans, or markdown range semantics change, these tests may need adjustment. The tests cover narrow raw-fragment cases only; they do not validate sugared comments, multi-fragment matching, escapes, included files, or macro-expanded fragments.

## Test and Build Signals

Primary signals are `cargo test` or compiler test invocations that include `rustc_resolve` unit tests. Passing assertions show that raw single-byte and UTF-8 doc contents map to the correct source byte spans. Broader rustdoc UI tests are still needed for link and fragment behavior beyond these unit cases.
