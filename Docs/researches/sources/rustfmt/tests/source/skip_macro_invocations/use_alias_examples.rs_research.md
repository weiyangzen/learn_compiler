# Research: sources/rustfmt/tests/source/skip_macro_invocations/use_alias_examples.rs

## Purpose
Exercises rustfmt skip-macro-invocation handling, checking which macro calls are preserved or formatted under the configured skip rules. The file is a source-side rustfmt test input with 32 logical lines, 675 bytes, and a maximum line length of 65 characters. Key formatting pressure points detected here are: comments/doc comments, macro definitions or invocations, imports/use ordering, string/comment wrapping.

## Important APIs/Data Structures
- Functions: none declared directly.
- Types and traits: structs none declared directly; enums none declared directly; traits none declared directly; type aliases none declared directly.
- Implementations and constants: impl targets none declared directly; consts `_`; statics none declared directly.
- Macros: definitions none declared directly; invocations `aaa`, `ccc`, `eee`, `fff`.
- Test/config directives observed near the top of the file: `// rustfmt-skip_macro_invocations: ["aaa","ccc"]`.

## Control Flow
The fixture is mostly declarative or expression-light. Its formatter value is in item boundaries, token grouping, comments, attributes, imports, or module declarations rather than runtime branching.

## Dependencies
- Import-like dependencies declared directly: `use crate::{aaa, bbb, ddd};`, `use crate::bbb as ccc;`, `use crate::ddd as eee;`.
- No direct module declarations were detected.

## Integration Points
This source file integrates with rustfmt through the formatter test harness that reads files under `tests/source` and compares formatted output against the corresponding `tests/target` expectation. Its path and filename are part of the test contract: issue-numbered files document regressions, while grouped directories exercise module discovery, configuration inheritance, or style-edition variants.

## Risks
- comment movement, markdown wrapping, and doc-comment normalization can change visible documentation or expected spacing.
- macro token trees may not parse like ordinary Rust expressions and can be damaged by over-eager rewriting.
- reordering imports or modules can change the expected fixture output even when Rust semantics are unchanged.

## Test/Build Signals
- Source fixture path: `sources/rustfmt/tests/source/skip_macro_invocations/use_alias_examples.rs`.
- Generated report path: `Docs/researches/sources/rustfmt/tests/source/skip_macro_invocations/use_alias_examples.rs_research.md`.
- Parsed surface metrics: 0 functions, 0 structs, 0 enums, 0 traits, 0 impl blocks, 4 macro invocations, 3 import lines.
- Primary validation signal is rustfmt output comparison, not standalone compilation; many source fixtures intentionally contain partial, unstable, or formatting-focused code.
- Local directives should be honored before assuming default rustfmt settings.
