# Research: sources/rustfmt/tests/source/issue_6381_style_edition_2027.rs

## Purpose
Regression source fixture for the named rustfmt issue; it preserves the syntax pattern that previously needed stable formatting behavior. The file is a source-side rustfmt test input with 11 logical lines, 359 bytes, and a maximum line length of 101 characters. Key formatting pressure points detected here are: comments/doc comments, edition/style fixture naming.

## Important APIs/Data Structures
- Functions: `my_function_no_wrap_at_exactly_100_characters_wide`, `my_function_wraps_at_at_exactly_101_characters_wide`.
- Types and traits: structs none declared directly; enums none declared directly; traits none declared directly; type aliases none declared directly.
- Implementations and constants: impl targets none declared directly; consts none declared directly; statics none declared directly.
- Macros: definitions none declared directly; invocations none declared directly.
- Test/config directives observed near the top of the file: `// rustfmt-style_edition: 2027`.

## Control Flow
The fixture is mostly declarative or expression-light. Its formatter value is in item boundaries, token grouping, comments, attributes, imports, or module declarations rather than runtime branching.
Named function bodies or signatures such as `my_function_no_wrap_at_exactly_100_characters_wide`, `my_function_wraps_at_at_exactly_101_characters_wide` provide the primary entry points for any contained expressions.

## Dependencies
- No direct `use` or `extern crate` dependencies were detected in this fixture.
- No direct module declarations were detected.

## Integration Points
This source file integrates with rustfmt through the formatter test harness that reads files under `tests/source` and compares formatted output against the corresponding `tests/target` expectation. Its path and filename are part of the test contract: issue-numbered files document regressions, while grouped directories exercise module discovery, configuration inheritance, or style-edition variants.
The filename indicates a version or style-edition variant, so comparisons should be made against the matching configuration rather than treated as a generic formatting case.

## Risks
- comment movement, markdown wrapping, and doc-comment normalization can change visible documentation or expected spacing.

## Test/Build Signals
- Source fixture path: `sources/rustfmt/tests/source/issue_6381_style_edition_2027.rs`.
- Generated report path: `Docs/researches/sources/rustfmt/tests/source/issue_6381_style_edition_2027.rs_research.md`.
- Parsed surface metrics: 2 functions, 0 structs, 0 enums, 0 traits, 0 impl blocks, 0 macro invocations, 0 import lines.
- Primary validation signal is rustfmt output comparison, not standalone compilation; many source fixtures intentionally contain partial, unstable, or formatting-focused code.
- Local directives should be honored before assuming default rustfmt settings.
