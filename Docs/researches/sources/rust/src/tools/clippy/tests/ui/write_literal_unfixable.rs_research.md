# Research: sources/rust/src/tools/clippy/tests/ui/write_literal_unfixable.rs

## Purpose
Unfixable companion for `clippy::write_literal`, keeping cases where the lint is valid but automatic edits should not be produced. The source currently has 16 lines and 269 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Important test surface: a compact `//@no-rustfix` fixture around literal formatting. Named items include function `escaping`. Active Clippy lint markers found: `clippy::write_literal`.

## Control Flow
Compiletest compiles the fixture with the crate-level lint attributes/directives, Clippy walks the example expressions, and comments such as `~` annotations mark the lines where diagnostics should appear. The `main` function and helper modules intentionally mix lint-positive and lint-negative examples so regressions show up as changed UI output.

## Dependencies
standard library APIs used by the examples.

## Integration Points
Lives under `src/tools/clippy/tests/ui`, so it is consumed by Clippy compiletest UI suites and compared with generated `.stderr`/`.fixed` expectations maintained beside the test tree.

## Risks
The fixture is sensitive to type inference, macro span classification, MSRV/edition gates, and diagnostic wording. A change in Rust formatting, iterator, pointer, or process APIs can make previously fixable suggestions invalid or alter expected spans.

## Test/Build Signals
marked `//@no-rustfix`, so diagnostics are expected but automatic suggestion application is not. Relevant directives/attributes include: //@no-rustfix; #![allow(unused_must_use)]; #![warn(clippy::write_literal)].
