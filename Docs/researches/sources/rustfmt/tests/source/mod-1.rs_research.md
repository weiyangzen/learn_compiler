# Research: sources/rustfmt/tests/source/mod-1.rs

## Purpose
Rustfmt source fixture covering the file-specific syntax mix so formatter output can be compared against the expected target fixture. The file is a source-side rustfmt test input with 29 logical lines, 510 bytes, and a maximum line length of 47 characters. Key formatting pressure points detected here are: comments/doc comments, module declarations.

## Important APIs/Data Structures
- Functions: `foo`, `freopen`.
- Types and traits: structs none declared directly; enums none declared directly; traits none declared directly; type aliases none declared directly.
- Implementations and constants: impl targets none declared directly; consts none declared directly; statics none declared directly.
- Macros: definitions none declared directly; invocations none declared directly.

## Control Flow
The fixture is mostly declarative or expression-light. Its formatter value is in item boundaries, token grouping, comments, attributes, imports, or module declarations rather than runtime branching.
Named function bodies or signatures such as `foo`, `freopen` provide the primary entry points for any contained expressions.

## Dependencies
- No direct `use` or `extern crate` dependencies were detected in this fixture.
- Module declarations in this file: `foo`, `bar`, `baz`, `qux`, `boxed`, `x`, `y`. These may resolve to sibling files when the rustfmt test harness follows modules.

## Integration Points
This source file integrates with rustfmt through the formatter test harness that reads files under `tests/source` and compares formatted output against the corresponding `tests/target` expectation. Its path and filename are part of the test contract: issue-numbered files document regressions, while grouped directories exercise module discovery, configuration inheritance, or style-edition variants.

## Risks
- comment movement, markdown wrapping, and doc-comment normalization can change visible documentation or expected spacing.
- reordering imports or modules can change the expected fixture output even when Rust semantics are unchanged.

## Test/Build Signals
- Source fixture path: `sources/rustfmt/tests/source/mod-1.rs`.
- Generated report path: `Docs/researches/sources/rustfmt/tests/source/mod-1.rs_research.md`.
- Parsed surface metrics: 2 functions, 0 structs, 0 enums, 0 traits, 0 impl blocks, 0 macro invocations, 0 import lines.
- Primary validation signal is rustfmt output comparison, not standalone compilation; many source fixtures intentionally contain partial, unstable, or formatting-focused code.
