# Research: sources/rustfmt/tests/source/multiple.rs

## Purpose
Rustfmt source fixture covering the file-specific syntax mix so formatter output can be compared against the expected target fixture. The file is a source-side rustfmt test input with 134 logical lines, 3824 bytes, and a maximum line length of 246 characters. Key formatting pressure points detected here are: attributes, comments/doc comments, macro definitions or invocations, imports/use ordering, module declarations, trait/impl formatting, struct/enum/type layout, pattern or match formatting, control-flow expressions, string/comment wrapping.

## Important APIs/Data Structures
- Functions: `foo`, `baz`, `qux`, `f2`, `f3`, `nodes`, `edges`, `source`, `target`, `main`, `deconstruct`.
- Types and traits: structs `Foo`, `Bar`; enums none declared directly; traits `GraphWalk`; type aliases none declared directly.
- Implementations and constants: impl targets `Bar`; consts none declared directly; statics none declared directly.
- Macros: definitions none declared directly; invocations `hello`, `println`.
- Attributes/directives present in the syntax stream include: `#[attr1] extern crate foo;`, `#[attr2] #[attr3] extern crate foo;`, `#[attr1]extern crate foo;`, `#[attr2]#[attr3]extern crate foo;`, `#[rustfmt::skip]`, `#[an_attribute]`, `#[AnAttribute]`.
- Test/config directives observed near the top of the file: `// rustfmt-normalize_comments: true`, `// rustfmt-wrap_comments: true`, `// rustfmt-format_strings: true`, `#[rustfmt::skip]`.

## Control Flow
The fixture includes while loops, for loops, explicit returns. These constructs matter because rustfmt has to preserve expression boundaries while deciding whether branches, arms, and blocks fit on one line or need vertical layout.
Named function bodies or signatures such as `foo`, `baz`, `qux`, `f2`, `f3` provide the primary entry points for any contained expressions.

## Dependencies
- Import-like dependencies declared directly: `use std::cell::*;`, `use std::{any, ascii, self, borrow, boxed, char, borrow, boxed, char, borrow, borrow, boxed, char, borrow, boxed, char, borrow, boxed, char, borrow, boxed, char`.
- Module declarations in this file: `doc`, `other`, `a`. These may resolve to sibling files when the rustfmt test harness follows modules.

## Integration Points
This source file integrates with rustfmt through the formatter test harness that reads files under `tests/source` and compares formatted output against the corresponding `tests/target` expectation. Its path and filename are part of the test contract: issue-numbered files document regressions, while grouped directories exercise module discovery, configuration inheritance, or style-edition variants.
Module children referenced by `mod` statements include `doc`, `other`, so changes can affect multi-file formatting traversal.

## Risks
- comment movement, markdown wrapping, and doc-comment normalization can change visible documentation or expected spacing.
- macro token trees may not parse like ordinary Rust expressions and can be damaged by over-eager rewriting.
- reordering imports or modules can change the expected fixture output even when Rust semantics are unchanged.
- where-clauses, generics, associated items, and impl headers can overflow or lose comments if rewritten incorrectly.
- field alignment, tuple layout, variants, and trailing commas are sensitive to width heuristics.

## Test/Build Signals
- Source fixture path: `sources/rustfmt/tests/source/multiple.rs`.
- Generated report path: `Docs/researches/sources/rustfmt/tests/source/multiple.rs_research.md`.
- Parsed surface metrics: 11 functions, 2 structs, 0 enums, 1 traits, 1 impl blocks, 2 macro invocations, 2 import lines.
- Primary validation signal is rustfmt output comparison, not standalone compilation; many source fixtures intentionally contain partial, unstable, or formatting-focused code.
- Local directives should be honored before assuming default rustfmt settings.
