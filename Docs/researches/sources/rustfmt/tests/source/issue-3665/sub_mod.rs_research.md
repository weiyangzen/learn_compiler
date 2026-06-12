# Research: sources/rustfmt/tests/source/issue-3665/sub_mod.rs

## Purpose
Regression source fixture for the named rustfmt issue; it preserves the syntax pattern that previously needed stable formatting behavior. The file is a source-side rustfmt test input with 14 logical lines, 364 bytes, and a maximum line length of 73 characters. Key formatting pressure points detected here are: attributes.

## Important APIs/Data Structures
- Functions: `foo`, `bar`, `baz`.
- Types and traits: structs none declared directly; enums none declared directly; traits none declared directly; type aliases none declared directly.
- Implementations and constants: impl targets none declared directly; consts none declared directly; statics none declared directly.
- Macros: definitions none declared directly; invocations none declared directly.
- Attributes/directives present in the syntax stream include: `#[rustfmt::skip::attributes(more_skip)]`, `#[more_skip(should,`, `#[skip_mod_attr(should, skip,`, `#[skip_attr(should, not,`.
- Test/config directives observed near the top of the file: `#[rustfmt::skip::attributes(more_skip)]`.

## Control Flow
The fixture is mostly declarative or expression-light. Its formatter value is in item boundaries, token grouping, comments, attributes, imports, or module declarations rather than runtime branching.
Named function bodies or signatures such as `foo`, `bar`, `baz` provide the primary entry points for any contained expressions.

## Dependencies
- No direct `use` or `extern crate` dependencies were detected in this fixture.
- No direct module declarations were detected.

## Integration Points
This source file integrates with rustfmt through the formatter test harness that reads files under `tests/source` and compares formatted output against the corresponding `tests/target` expectation. Its path and filename are part of the test contract: issue-numbered files document regressions, while grouped directories exercise module discovery, configuration inheritance, or style-edition variants.

## Risks
- the main risk is treating this as production Rust rather than as a precise formatter regression fixture.

## Test/Build Signals
- Source fixture path: `sources/rustfmt/tests/source/issue-3665/sub_mod.rs`.
- Generated report path: `Docs/researches/sources/rustfmt/tests/source/issue-3665/sub_mod.rs_research.md`.
- Parsed surface metrics: 3 functions, 0 structs, 0 enums, 0 traits, 0 impl blocks, 0 macro invocations, 0 import lines.
- Primary validation signal is rustfmt output comparison, not standalone compilation; many source fixtures intentionally contain partial, unstable, or formatting-focused code.
- Local directives should be honored before assuming default rustfmt settings.
