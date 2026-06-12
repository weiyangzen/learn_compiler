# Research: sources/rustfmt/tests/source/issue-3198.rs

## Purpose
Regression source fixture for the named rustfmt issue; it preserves the syntax pattern that previously needed stable formatting behavior. The file is a source-side rustfmt test input with 99 logical lines, 1893 bytes, and a maximum line length of 51 characters. Key formatting pressure points detected here are: comments/doc comments, trait/impl formatting, string/comment wrapping.

## Important APIs/Data Structures
- Functions: `foo_one_pre`, `foo_one_post`, `foo_pre`, `foo_post`, `bar_pre`, `bar_post`, `baz_pre`, `baz_post`, `baz_tree_pre`, `baz_tree_post`, `multi_line`, `two_line_comment`.
- Types and traits: structs none declared directly; enums none declared directly; traits none declared directly; type aliases none declared directly.
- Implementations and constants: impl targets `TestTrait`; consts none declared directly; statics none declared directly.
- Macros: definitions none declared directly; invocations none declared directly.

## Control Flow
The fixture is mostly declarative or expression-light. Its formatter value is in item boundaries, token grouping, comments, attributes, imports, or module declarations rather than runtime branching.
Named function bodies or signatures such as `foo_one_pre`, `foo_one_post`, `foo_pre`, `foo_post`, `bar_pre` provide the primary entry points for any contained expressions.

## Dependencies
- No direct `use` or `extern crate` dependencies were detected in this fixture.
- No direct module declarations were detected.

## Integration Points
This source file integrates with rustfmt through the formatter test harness that reads files under `tests/source` and compares formatted output against the corresponding `tests/target` expectation. Its path and filename are part of the test contract: issue-numbered files document regressions, while grouped directories exercise module discovery, configuration inheritance, or style-edition variants.

## Risks
- comment movement, markdown wrapping, and doc-comment normalization can change visible documentation or expected spacing.
- where-clauses, generics, associated items, and impl headers can overflow or lose comments if rewritten incorrectly.

## Test/Build Signals
- Source fixture path: `sources/rustfmt/tests/source/issue-3198.rs`.
- Generated report path: `Docs/researches/sources/rustfmt/tests/source/issue-3198.rs_research.md`.
- Parsed surface metrics: 12 functions, 0 structs, 0 enums, 0 traits, 1 impl blocks, 0 macro invocations, 0 import lines.
- Primary validation signal is rustfmt output comparison, not standalone compilation; many source fixtures intentionally contain partial, unstable, or formatting-focused code.
