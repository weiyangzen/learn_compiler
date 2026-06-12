# Research: sources/rustfmt/tests/source/item-brace-style-always-next-line.rs

## Purpose
Rustfmt source fixture covering the file-specific syntax mix so formatter output can be compared against the expected target fixture. The file is a source-side rustfmt test input with 64 logical lines, 829 bytes, and a maximum line length of 71 characters. Key formatting pressure points detected here are: comments/doc comments, module declarations, trait/impl formatting, struct/enum/type layout, control-flow expressions.

## Important APIs/Data Structures
- Functions: `function`.
- Types and traits: structs `B`, `D`; enums `A`, `C`; traits `Trait`, `Trait2`, `Trait3`; type aliases none declared directly.
- Implementations and constants: impl targets `Trait for T`; consts none declared directly; statics none declared directly.
- Macros: definitions none declared directly; invocations none declared directly.
- Test/config directives observed near the top of the file: `// rustfmt-brace_style: AlwaysNextLine`.

## Control Flow
The fixture includes for loops. These constructs matter because rustfmt has to preserve expression boundaries while deciding whether branches, arms, and blocks fit on one line or need vertical layout.
Named function bodies or signatures such as `function` provide the primary entry points for any contained expressions.

## Dependencies
- No direct `use` or `extern crate` dependencies were detected in this fixture.
- Module declarations in this file: `M`. These may resolve to sibling files when the rustfmt test harness follows modules.

## Integration Points
This source file integrates with rustfmt through the formatter test harness that reads files under `tests/source` and compares formatted output against the corresponding `tests/target` expectation. Its path and filename are part of the test contract: issue-numbered files document regressions, while grouped directories exercise module discovery, configuration inheritance, or style-edition variants.

## Risks
- comment movement, markdown wrapping, and doc-comment normalization can change visible documentation or expected spacing.
- reordering imports or modules can change the expected fixture output even when Rust semantics are unchanged.
- where-clauses, generics, associated items, and impl headers can overflow or lose comments if rewritten incorrectly.
- field alignment, tuple layout, variants, and trailing commas are sensitive to width heuristics.

## Test/Build Signals
- Source fixture path: `sources/rustfmt/tests/source/item-brace-style-always-next-line.rs`.
- Generated report path: `Docs/researches/sources/rustfmt/tests/source/item-brace-style-always-next-line.rs_research.md`.
- Parsed surface metrics: 1 functions, 2 structs, 2 enums, 3 traits, 1 impl blocks, 0 macro invocations, 0 import lines.
- Primary validation signal is rustfmt output comparison, not standalone compilation; many source fixtures intentionally contain partial, unstable, or formatting-focused code.
- Local directives should be honored before assuming default rustfmt settings.
