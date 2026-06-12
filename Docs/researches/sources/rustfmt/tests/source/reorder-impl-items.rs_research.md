# Research: sources/rustfmt/tests/source/reorder-impl-items.rs

## Purpose
Exercises import/module reordering behavior and the boundaries where rustfmt should preserve source ordering. The file is a source-side rustfmt test input with 15 logical lines, 437 bytes, and a maximum line length of 65 characters. Key formatting pressure points detected here are: comments/doc comments, trait/impl formatting, pattern or match formatting, control-flow expressions.

## Important APIs/Data Structures
- Functions: `send_to`, `parse`.
- Types and traits: structs none declared directly; enums none declared directly; traits none declared directly; type aliases none declared directly.
- Implementations and constants: impl targets `Command<'a>`; consts none declared directly; statics none declared directly.
- Macros: definitions none declared directly; invocations none declared directly.
- Test/config directives observed near the top of the file: `// rustfmt-reorder_impl_items: true`.

## Control Flow
The fixture includes match arms. These constructs matter because rustfmt has to preserve expression boundaries while deciding whether branches, arms, and blocks fit on one line or need vertical layout.
Named function bodies or signatures such as `send_to`, `parse` provide the primary entry points for any contained expressions.

## Dependencies
- No direct `use` or `extern crate` dependencies were detected in this fixture.
- No direct module declarations were detected.

## Integration Points
This source file integrates with rustfmt through the formatter test harness that reads files under `tests/source` and compares formatted output against the corresponding `tests/target` expectation. Its path and filename are part of the test contract: issue-numbered files document regressions, while grouped directories exercise module discovery, configuration inheritance, or style-edition variants.

## Risks
- comment movement, markdown wrapping, and doc-comment normalization can change visible documentation or expected spacing.
- where-clauses, generics, associated items, and impl headers can overflow or lose comments if rewritten incorrectly.

## Test/Build Signals
- Source fixture path: `sources/rustfmt/tests/source/reorder-impl-items.rs`.
- Generated report path: `Docs/researches/sources/rustfmt/tests/source/reorder-impl-items.rs_research.md`.
- Parsed surface metrics: 2 functions, 0 structs, 0 enums, 0 traits, 1 impl blocks, 0 macro invocations, 0 import lines.
- Primary validation signal is rustfmt output comparison, not standalone compilation; many source fixtures intentionally contain partial, unstable, or formatting-focused code.
- Local directives should be honored before assuming default rustfmt settings.
