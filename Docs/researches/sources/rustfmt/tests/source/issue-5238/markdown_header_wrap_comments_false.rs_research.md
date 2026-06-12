# Research: sources/rustfmt/tests/source/issue-5238/markdown_header_wrap_comments_false.rs

## Purpose
Exercises comment and markdown wrapping behavior, with emphasis on itemized blocks, doc comments, or comment placement. The file is a source-side rustfmt test input with 11 logical lines, 597 bytes, and a maximum line length of 132 characters. Key formatting pressure points detected here are: comments/doc comments, string/comment wrapping.

## Important APIs/Data Structures
- Functions: `not_documented_with_markdown_header`, `documented_with_markdown_header`.
- Types and traits: structs none declared directly; enums none declared directly; traits none declared directly; type aliases none declared directly.
- Implementations and constants: impl targets none declared directly; consts none declared directly; statics none declared directly.
- Macros: definitions none declared directly; invocations none declared directly.
- Test/config directives observed near the top of the file: `// rustfmt-wrap_comments: false`, `/// no markdown header so rustfmt should wrap this comment when `format_code_in_doc_comments = true` and `wrap_comments = true``, `// This is just a normal inline comment so rustfmt should wrap this comment when `wrap_comments = true``, `/// # We're using a markdown header here so rustfmt should refuse to wrap this comment in all circumstances`, `// # We're using a markdown header in an inline comment. rustfmt should be able to wrap this comment when `wrap_comments = true``.

## Control Flow
The fixture is mostly declarative or expression-light. Its formatter value is in item boundaries, token grouping, comments, attributes, imports, or module declarations rather than runtime branching.
Named function bodies or signatures such as `not_documented_with_markdown_header`, `documented_with_markdown_header` provide the primary entry points for any contained expressions.

## Dependencies
- No direct `use` or `extern crate` dependencies were detected in this fixture.
- No direct module declarations were detected.

## Integration Points
This source file integrates with rustfmt through the formatter test harness that reads files under `tests/source` and compares formatted output against the corresponding `tests/target` expectation. Its path and filename are part of the test contract: issue-numbered files document regressions, while grouped directories exercise module discovery, configuration inheritance, or style-edition variants.

## Risks
- comment movement, markdown wrapping, and doc-comment normalization can change visible documentation or expected spacing.

## Test/Build Signals
- Source fixture path: `sources/rustfmt/tests/source/issue-5238/markdown_header_wrap_comments_false.rs`.
- Generated report path: `Docs/researches/sources/rustfmt/tests/source/issue-5238/markdown_header_wrap_comments_false.rs_research.md`.
- Parsed surface metrics: 2 functions, 0 structs, 0 enums, 0 traits, 0 impl blocks, 0 macro invocations, 0 import lines.
- Primary validation signal is rustfmt output comparison, not standalone compilation; many source fixtures intentionally contain partial, unstable, or formatting-focused code.
- Local directives should be honored before assuming default rustfmt settings.
