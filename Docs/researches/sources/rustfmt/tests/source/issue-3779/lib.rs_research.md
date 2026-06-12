# Research: sources/rustfmt/tests/source/issue-3779/lib.rs

## Purpose
Regression source fixture for the named rustfmt issue; it preserves the syntax pattern that previously needed stable formatting behavior. The file is a source-side rustfmt test input with 9 logical lines, 126 bytes, and a maximum line length of 34 characters. Key formatting pressure points detected here are: attributes, comments/doc comments, macro definitions or invocations, module declarations, string/comment wrapping.

## Important APIs/Data Structures
- Functions: `foo`.
- Types and traits: structs none declared directly; enums none declared directly; traits none declared directly; type aliases none declared directly.
- Implementations and constants: impl targets none declared directly; consts none declared directly; statics none declared directly.
- Macros: definitions none declared directly; invocations `println`.
- Attributes/directives present in the syntax stream include: `#[path = "ice.rs"]`.
- Test/config directives observed near the top of the file: `// rustfmt-unstable: true`, `// rustfmt-config: issue-3779.toml`, `#[path = "ice.rs"]`.

## Control Flow
The fixture is mostly declarative or expression-light. Its formatter value is in item boundaries, token grouping, comments, attributes, imports, or module declarations rather than runtime branching.
Named function bodies or signatures such as `foo` provide the primary entry points for any contained expressions.

## Dependencies
- No direct `use` or `extern crate` dependencies were detected in this fixture.
- Module declarations in this file: `ice`. These may resolve to sibling files when the rustfmt test harness follows modules.

## Integration Points
This source file integrates with rustfmt through the formatter test harness that reads files under `tests/source` and compares formatted output against the corresponding `tests/target` expectation. Its path and filename are part of the test contract: issue-numbered files document regressions, while grouped directories exercise module discovery, configuration inheritance, or style-edition variants.
Module children referenced by `mod` statements include `ice`, so changes can affect multi-file formatting traversal.

## Risks
- comment movement, markdown wrapping, and doc-comment normalization can change visible documentation or expected spacing.
- macro token trees may not parse like ordinary Rust expressions and can be damaged by over-eager rewriting.
- reordering imports or modules can change the expected fixture output even when Rust semantics are unchanged.

## Test/Build Signals
- Source fixture path: `sources/rustfmt/tests/source/issue-3779/lib.rs`.
- Generated report path: `Docs/researches/sources/rustfmt/tests/source/issue-3779/lib.rs_research.md`.
- Parsed surface metrics: 1 functions, 0 structs, 0 enums, 0 traits, 0 impl blocks, 1 macro invocations, 0 import lines.
- Primary validation signal is rustfmt output comparison, not standalone compilation; many source fixtures intentionally contain partial, unstable, or formatting-focused code.
- Local directives should be honored before assuming default rustfmt settings.
