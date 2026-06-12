# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/markdown_remove.rs

## Purpose

`markdown_remove.rs` provides a small IDE utility for converting markdown-rich text into plain text while preserving readable prose and code block contents. It is used where rust-analyzer has markdown documentation or markup but needs a text-only representation, such as client paths that do not render markdown.

## Important APIs/data structures

- `remove_markdown(markdown: &str) -> String` is the only production API in the file.
- `pulldown_cmark::Parser` tokenizes the input markdown into `Event` values.
- `Event::Text` and `Event::Code` are copied into the output.
- Break-like events are normalized: soft breaks become spaces, hard breaks/rules/code-block ends become newlines, and paragraph ends become two newlines.
- HTML, footnote references, task markers, and most start/end tags are intentionally ignored.

## Control flow

`remove_markdown` preallocates an output `String` to the input length, streams parser events, and appends normalized text according to the event kind. After parsing, it trims trailing newlines by finding the last non-newline character and draining the suffix after that character. The trim logic adjusts to a UTF-8 character boundary before draining, which protects multi-byte trailing characters.

## Dependencies

- `pulldown_cmark` supplies markdown parsing semantics.
- `expect_test` appears only in tests.
- The implementation has no dependency on HIR, syntax trees, or IDE database state.

## Integration points

The utility integrates with higher-level markup/documentation presentation code by accepting raw markdown strings and returning plain `String` values. It is deliberately lossful: links become only their visible text, code blocks lose fences, and markdown structure is flattened.

## Risks

- The output is not a full markdown-to-text renderer: lists, tables, nested formatting, and HTML are not rendered structurally.
- Ignoring HTML may hide user-visible documentation content when docs embed meaningful HTML.
- Paragraph and code block newline choices are opinionated and can affect snapshot tests or client display.
- The trailing newline trim depends on correct char-boundary handling; tests cover multi-byte examples, but future trim changes could reintroduce UTF-8 slicing bugs.

## Test/build signals

The in-file tests cover a long documentation-style markdown sample with links, inline code, fenced Rust blocks, and paragraph wrapping. `on_char_boundary` specifically checks that Unicode text survives trailing newline trimming. Relevant validation is the `ide` crate test target containing `markdown_remove::tests`.
