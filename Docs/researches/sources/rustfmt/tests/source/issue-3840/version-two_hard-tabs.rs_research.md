# Research: sources/rustfmt/tests/source/issue-3840/version-two_hard-tabs.rs

## Purpose
Regression source fixture for the named rustfmt issue; it preserves the syntax pattern that previously needed stable formatting behavior. The file is a source-side rustfmt test input with 16 logical lines, 504 bytes, and a maximum line length of 157 characters. Key formatting pressure points detected here are: comments/doc comments, module declarations, trait/impl formatting, struct/enum/type layout, control-flow expressions, line ending or whitespace sensitivity.

## Important APIs/Data Structures
- Functions: none declared directly.
- Types and traits: structs none declared directly; enums none declared directly; traits none declared directly; type aliases `Ctx`, `Event`.
- Implementations and constants: impl targets `+ FromEvent<B>, A: Widget2<Ctx = C>, B: Widget2<Ctx = C>, C: for<'a> CtxFamily<'a>> Widget2 for WidgetEventLifter<Target, A, B>`; consts none declared directly; statics none declared directly.
- Macros: definitions none declared directly; invocations none declared directly.
- Test/config directives observed near the top of the file: `// rustfmt-hard_tabs: true`, `// rustfmt-style_edition: 2024`.

## Control Flow
The fixture includes for loops. These constructs matter because rustfmt has to preserve expression boundaries while deciding whether branches, arms, and blocks fit on one line or need vertical layout.

## Dependencies
- No direct `use` or `extern crate` dependencies were detected in this fixture.
- Module declarations in this file: `foo`. These may resolve to sibling files when the rustfmt test harness follows modules.

## Integration Points
This source file integrates with rustfmt through the formatter test harness that reads files under `tests/source` and compares formatted output against the corresponding `tests/target` expectation. Its path and filename are part of the test contract: issue-numbered files document regressions, while grouped directories exercise module discovery, configuration inheritance, or style-edition variants.
The filename indicates a version or style-edition variant, so comparisons should be made against the matching configuration rather than treated as a generic formatting case.

## Risks
- comment movement, markdown wrapping, and doc-comment normalization can change visible documentation or expected spacing.
- reordering imports or modules can change the expected fixture output even when Rust semantics are unchanged.
- line-ending, tab, or trailing-whitespace behavior is part of the test signal.
- where-clauses, generics, associated items, and impl headers can overflow or lose comments if rewritten incorrectly.
- field alignment, tuple layout, variants, and trailing commas are sensitive to width heuristics.

## Test/Build Signals
- Source fixture path: `sources/rustfmt/tests/source/issue-3840/version-two_hard-tabs.rs`.
- Generated report path: `Docs/researches/sources/rustfmt/tests/source/issue-3840/version-two_hard-tabs.rs_research.md`.
- Parsed surface metrics: 0 functions, 0 structs, 0 enums, 0 traits, 1 impl blocks, 0 macro invocations, 0 import lines.
- Primary validation signal is rustfmt output comparison, not standalone compilation; many source fixtures intentionally contain partial, unstable, or formatting-focused code.
- Local directives should be honored before assuming default rustfmt settings.
