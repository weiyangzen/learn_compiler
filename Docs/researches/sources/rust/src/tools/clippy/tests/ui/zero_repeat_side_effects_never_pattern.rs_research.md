# Research: sources/rust/src/tools/clippy/tests/ui/zero_repeat_side_effects_never_pattern.rs

## Purpose
Nightly never-type fixture for `clippy::zero_repeat_side_effects`, covering never-pattern/diverging expressions inside zero repetitions. The source currently has 9 lines and 265 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Important test surface: `#![feature(never_type)]`, diverging subexpression allowance, and issue-specific code. Named items include function `issue_14998`. Active Clippy lint markers found: `clippy::diverging_sub_expression`, `clippy::zero_repeat_side_effects`.

## Control Flow
Compiletest compiles the fixture with the crate-level lint attributes/directives, Clippy walks the example expressions, and comments such as `~` annotations mark the lines where diagnostics should appear. The `main` function and helper modules intentionally mix lint-positive and lint-negative examples so regressions show up as changed UI output.

## Dependencies
only the Rust compiler, Clippy lint driver, and compiletest UI harness.

## Integration Points
Lives under `src/tools/clippy/tests/ui`, so it is consumed by Clippy compiletest UI suites and compared with generated `.stderr`/`.fixed` expectations maintained beside the test tree.

## Risks
The fixture is sensitive to type inference, macro span classification, MSRV/edition gates, and diagnostic wording. A change in Rust formatting, iterator, pointer, or process APIs can make previously fixable suggestions invalid or alter expected spans.

## Test/Build Signals
validated by Clippy UI testing against expected diagnostics and stderr snapshots. Relevant directives/attributes include: #![warn(clippy::zero_repeat_side_effects)]; #![allow(clippy::diverging_sub_expression)]; #![feature(never_type)].
