# Research: sources/rustfmt/tests/source/structs.rs

## Purpose
Exercises formatting of struct declarations, tuple structs, struct literals, fields, attributes, and related comments. The file is a source-side rustfmt test input with 298 logical lines, 7528 bytes, and a maximum line length of 133 characters. Key formatting pressure points detected here are: attributes, comments/doc comments, module declarations, struct/enum/type layout, control-flow expressions, string/comment wrapping.

## Important APIs/Data Structures
- Functions: `foo`.
- Types and traits: structs `Foo`, `S`, `X`, `Writebatch`, `Bar`, `NewType`, `NewInt`, `Qux`, `Tuple`, `Baz`, `State`, `Palette`; enums none declared directly; traits none declared directly; type aliases none declared directly.
- Implementations and constants: impl targets none declared directly; consts none declared directly; statics none declared directly.
- Macros: definitions none declared directly; invocations none declared directly.
- Attributes/directives present in the syntax stream include: `#[AnAttribute]`, `#[rustfmt::skip]`, `#[doc(hidden)]`, `#[allow(unused)] // TODO: use`, `#[allow(missing_docs)]`, `#[allow(dead_code)] //only used for holding the internal pointer`, `#[AnAttr]`, `#[rustfmt::skip] pub host:String, // Post comment BBBBBBBBBBBBBB BBBBBBBBBBBBBBBB BBBBBBBBBBBBBBBB BBBBBBBBBBBBBBBBB BBB`.
- Test/config directives observed near the top of the file: `// rustfmt-normalize_comments: true`, `// rustfmt-wrap_comments: true`, `#[rustfmt::skip]`.

## Control Flow
The fixture includes for loops, try/question-mark propagation. These constructs matter because rustfmt has to preserve expression boundaries while deciding whether branches, arms, and blocks fit on one line or need vertical layout.
Named function bodies or signatures such as `foo` provide the primary entry points for any contained expressions.

## Dependencies
- No direct `use` or `extern crate` dependencies were detected in this fixture.
- Module declarations in this file: `m`. These may resolve to sibling files when the rustfmt test harness follows modules.

## Integration Points
This source file integrates with rustfmt through the formatter test harness that reads files under `tests/source` and compares formatted output against the corresponding `tests/target` expectation. Its path and filename are part of the test contract: issue-numbered files document regressions, while grouped directories exercise module discovery, configuration inheritance, or style-edition variants.

## Risks
- comment movement, markdown wrapping, and doc-comment normalization can change visible documentation or expected spacing.
- reordering imports or modules can change the expected fixture output even when Rust semantics are unchanged.
- field alignment, tuple layout, variants, and trailing commas are sensitive to width heuristics.

## Test/Build Signals
- Source fixture path: `sources/rustfmt/tests/source/structs.rs`.
- Generated report path: `Docs/researches/sources/rustfmt/tests/source/structs.rs_research.md`.
- Parsed surface metrics: 1 functions, 12 structs, 0 enums, 0 traits, 0 impl blocks, 0 macro invocations, 0 import lines.
- Primary validation signal is rustfmt output comparison, not standalone compilation; many source fixtures intentionally contain partial, unstable, or formatting-focused code.
- Local directives should be honored before assuming default rustfmt settings.
