# Research: sources/rustfmt/tests/source/reorder_modules_2027/disabled_style_edition_2027.rs

## Purpose
Exercises rustfmt module ordering, especially natural sorting and style-edition-specific ordering behavior for module names. The file is a source-side rustfmt test input with 47 logical lines, 502 bytes, and a maximum line length of 33 characters. Key formatting pressure points detected here are: comments/doc comments, module declarations, edition/style fixture naming.

## Important APIs/Data Structures
- Functions: none declared directly.
- Types and traits: structs none declared directly; enums none declared directly; traits none declared directly; type aliases none declared directly.
- Implementations and constants: impl targets none declared directly; consts none declared directly; statics none declared directly.
- Macros: definitions none declared directly; invocations none declared directly.
- Test/config directives observed near the top of the file: `// rustfmt-style_edition: 2027`, `// rustfmt-reorder_modules: false`.

## Control Flow
The fixture is mostly declarative or expression-light. Its formatter value is in item boundaries, token grouping, comments, attributes, imports, or module declarations rather than runtime branching.

## Dependencies
- No direct `use` or `extern crate` dependencies were detected in this fixture.
- Module declarations in this file: `x86`, `v0s`, `v001`, `x87`, `zyxwv`, `A2`, `ZYXW`, `w5s009t`, `u8`, `x86_128`, `_ZYXW`, `ZY_XW`. These may resolve to sibling files when the rustfmt test harness follows modules.

## Integration Points
This source file integrates with rustfmt through the formatter test harness that reads files under `tests/source` and compares formatted output against the corresponding `tests/target` expectation. Its path and filename are part of the test contract: issue-numbered files document regressions, while grouped directories exercise module discovery, configuration inheritance, or style-edition variants.
Module children referenced by `mod` statements include `x86`, `v0s`, `v001`, `x87`, `zyxwv`, `A2`, `ZYXW`, `w5s009t`, `u8`, `x86_128`, so changes can affect multi-file formatting traversal.
The filename indicates a version or style-edition variant, so comparisons should be made against the matching configuration rather than treated as a generic formatting case.

## Risks
- comment movement, markdown wrapping, and doc-comment normalization can change visible documentation or expected spacing.
- reordering imports or modules can change the expected fixture output even when Rust semantics are unchanged.

## Test/Build Signals
- Source fixture path: `sources/rustfmt/tests/source/reorder_modules_2027/disabled_style_edition_2027.rs`.
- Generated report path: `Docs/researches/sources/rustfmt/tests/source/reorder_modules_2027/disabled_style_edition_2027.rs_research.md`.
- Parsed surface metrics: 0 functions, 0 structs, 0 enums, 0 traits, 0 impl blocks, 0 macro invocations, 0 import lines.
- Primary validation signal is rustfmt output comparison, not standalone compilation; many source fixtures intentionally contain partial, unstable, or formatting-focused code.
- Local directives should be honored before assuming default rustfmt settings.
