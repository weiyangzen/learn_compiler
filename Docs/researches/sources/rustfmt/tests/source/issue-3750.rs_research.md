# Research: sources/rustfmt/tests/source/issue-3750.rs

## Purpose
Regression source fixture for the named rustfmt issue; it preserves the syntax pattern that previously needed stable formatting behavior. The file is a source-side rustfmt test input with 16 logical lines, 184 bytes, and a maximum line length of 37 characters. Key formatting pressure points detected here are: comments/doc comments, imports/use ordering, module declarations, struct/enum/type layout.

## Important APIs/Data Structures
- Functions: `bar`, `main`.
- Types and traits: structs `Bar`; enums none declared directly; traits none declared directly; type aliases none declared directly.
- Implementations and constants: impl targets none declared directly; consts none declared directly; statics none declared directly.
- Macros: definitions none declared directly; invocations none declared directly.
- Test/config directives observed near the top of the file: `// rustfmt-imports_granularity: Crate`.

## Control Flow
The fixture is mostly declarative or expression-light. Its formatter value is in item boundaries, token grouping, comments, attributes, imports, or module declarations rather than runtime branching.
Named function bodies or signatures such as `bar`, `main` provide the primary entry points for any contained expressions.

## Dependencies
- Import-like dependencies declared directly: `use foo::bar;`, `use foo::bar::Bar;`.
- Module declarations in this file: `foo`, `bar`. These may resolve to sibling files when the rustfmt test harness follows modules.

## Integration Points
This source file integrates with rustfmt through the formatter test harness that reads files under `tests/source` and compares formatted output against the corresponding `tests/target` expectation. Its path and filename are part of the test contract: issue-numbered files document regressions, while grouped directories exercise module discovery, configuration inheritance, or style-edition variants.

## Risks
- comment movement, markdown wrapping, and doc-comment normalization can change visible documentation or expected spacing.
- reordering imports or modules can change the expected fixture output even when Rust semantics are unchanged.
- field alignment, tuple layout, variants, and trailing commas are sensitive to width heuristics.

## Test/Build Signals
- Source fixture path: `sources/rustfmt/tests/source/issue-3750.rs`.
- Generated report path: `Docs/researches/sources/rustfmt/tests/source/issue-3750.rs_research.md`.
- Parsed surface metrics: 2 functions, 1 structs, 0 enums, 0 traits, 0 impl blocks, 0 macro invocations, 2 import lines.
- Primary validation signal is rustfmt output comparison, not standalone compilation; many source fixtures intentionally contain partial, unstable, or formatting-focused code.
- Local directives should be honored before assuming default rustfmt settings.
