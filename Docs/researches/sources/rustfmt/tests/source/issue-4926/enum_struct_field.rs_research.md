# Research: sources/rustfmt/tests/source/issue-4926/enum_struct_field.rs

## Purpose
Regression source fixture for the named rustfmt issue; it preserves the syntax pattern that previously needed stable formatting behavior. The file is a source-side rustfmt test input with 35 logical lines, 808 bytes, and a maximum line length of 74 characters. Key formatting pressure points detected here are: attributes, comments/doc comments, macro definitions or invocations, trait/impl formatting, struct/enum/type layout, pattern or match formatting, control-flow expressions, string/comment wrapping.

## Important APIs/Data Structures
- Functions: `f_variant`, `main`.
- Types and traits: structs `InnerStructA`; enums `SomeEnumNamedD`; traits none declared directly; type aliases none declared directly.
- Implementations and constants: impl targets `SomeEnumNamedD`; consts none declared directly; statics none declared directly.
- Macros: definitions none declared directly; invocations `matches`, `println`.
- Attributes/directives present in the syntax stream include: `#[derive(Default)]`.
- Test/config directives observed near the top of the file: `// rustfmt-struct_field_align_threshold: 30`, `// rustfmt-enum_discrim_align_threshold: 30`, `// rustfmt-imports_layout: HorizontalVertical`.

## Control Flow
The fixture includes if/else branches. These constructs matter because rustfmt has to preserve expression boundaries while deciding whether branches, arms, and blocks fit on one line or need vertical layout.
Named function bodies or signatures such as `f_variant`, `main` provide the primary entry points for any contained expressions.

## Dependencies
- No direct `use` or `extern crate` dependencies were detected in this fixture.
- No direct module declarations were detected.

## Integration Points
This source file integrates with rustfmt through the formatter test harness that reads files under `tests/source` and compares formatted output against the corresponding `tests/target` expectation. Its path and filename are part of the test contract: issue-numbered files document regressions, while grouped directories exercise module discovery, configuration inheritance, or style-edition variants.

## Risks
- comment movement, markdown wrapping, and doc-comment normalization can change visible documentation or expected spacing.
- macro token trees may not parse like ordinary Rust expressions and can be damaged by over-eager rewriting.
- where-clauses, generics, associated items, and impl headers can overflow or lose comments if rewritten incorrectly.
- field alignment, tuple layout, variants, and trailing commas are sensitive to width heuristics.

## Test/Build Signals
- Source fixture path: `sources/rustfmt/tests/source/issue-4926/enum_struct_field.rs`.
- Generated report path: `Docs/researches/sources/rustfmt/tests/source/issue-4926/enum_struct_field.rs_research.md`.
- Parsed surface metrics: 2 functions, 1 structs, 1 enums, 0 traits, 1 impl blocks, 2 macro invocations, 0 import lines.
- Primary validation signal is rustfmt output comparison, not standalone compilation; many source fixtures intentionally contain partial, unstable, or formatting-focused code.
- Local directives should be honored before assuming default rustfmt settings.
