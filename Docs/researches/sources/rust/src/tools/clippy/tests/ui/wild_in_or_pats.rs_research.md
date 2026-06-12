# Research: sources/rust/src/tools/clippy/tests/ui/wild_in_or_pats.rs

## Purpose
Tests `clippy::wildcard_in_or_patterns`, warning when `_` appears inside an or-pattern and makes sibling alternatives redundant. The source currently has 114 lines and 2644 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Important test surface: plain matches, enum variants, struct patterns, exhaustive/non-exhaustive shapes, and allowed cases where the wildcard is intentional. Named items include function `main`, struct `NonExhaustiveStruct`, struct `ExhaustiveStruct`, enum `NonExhaustiveEnum`, enum `ExhaustiveEnum`. Active Clippy lint markers found: `clippy::wildcard_in_or_patterns`.

## Control Flow
Compiletest compiles the fixture with the crate-level lint attributes/directives, Clippy walks the example expressions, and comments such as `~` annotations mark the lines where diagnostics should appear. The `main` function and helper modules intentionally mix lint-positive and lint-negative examples so regressions show up as changed UI output.

## Dependencies
only the Rust compiler, Clippy lint driver, and compiletest UI harness.

## Integration Points
Lives under `src/tools/clippy/tests/ui`, so it is consumed by Clippy compiletest UI suites and compared with generated `.stderr`/`.fixed` expectations maintained beside the test tree.

## Risks
The fixture is sensitive to type inference, macro span classification, MSRV/edition gates, and diagnostic wording. A change in Rust formatting, iterator, pointer, or process APIs can make previously fixable suggestions invalid or alter expected spans.

## Test/Build Signals
validated by Clippy UI testing against expected diagnostics and stderr snapshots. Relevant directives/attributes include: #![warn(clippy::wildcard_in_or_patterns)].
