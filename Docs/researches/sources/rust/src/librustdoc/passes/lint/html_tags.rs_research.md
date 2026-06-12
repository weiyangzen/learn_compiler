# Research: sources/rust/src/librustdoc/passes/lint/html_tags.rs

## Purpose
This rustdoc lint detects malformed raw HTML in doc comments, including unclosed tags, unopened closing tags, invalid self-closing tags, incomplete tags, unclosed comments, and unclosed quoted attributes.

## Important APIs/Data Structures
`visit_item` is the lint entry point. `TagParser` stores parser state: open tag stack, current tag name, tag start offset, closing/opening state, attribute state, quote state, and assignment tracking. `ALLOWED_UNCLOSED` lists HTML void tags. Helpers such as `extract_path_backwards` and `extract_path_forward` find Rust-like generic paths for code-format suggestions.

## Control Flow
`visit_item` builds a pulldown-cmark parser with a broken-link callback that suppresses irrelevant HTML warnings inside intra-doc link references. It coalesces adjacent HTML events so multi-line HTML blocks can be parsed as one range, skips code blocks, and feeds `Event::Html` and `Event::InlineHtml` into `TagParser::extract_tags`. After event traversal, it emits any remaining unclosed comment, quote, incomplete tag, or open-tag diagnostics.

## Dependencies
The module uses pulldown-cmark events, itertools `coalesce`, rustc lexer identifier checks, rustdoc markdown options, `source_span_for_markdown_range`, and rustc lint diagnostics.

## Integration Points
It plugs into rustdoc lint passes and uses item link-name resolution to avoid duplicate reporting with broken intra-doc link linting. Diagnostics may suggest wrapping generic-looking text in backticks.

## Risks
HTML and Markdown grammars overlap with Rust generics, making false positives possible. Multi-event attribute parsing depends on state surviving across pulldown events. The self-closing check has special SVG/math handling that must stay aligned with HTML parsing expectations.

## Test/Build Signals
The sibling `html_tags/tests.rs` file unit-tests multi-line and multi-event attribute edge cases. Broader coverage should come from rustdoc UI tests.
