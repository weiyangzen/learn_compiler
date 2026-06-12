# Research: sources/rust/src/tools/clippy/tests/ui/zero_div_zero.rs

## Purpose
Tests `clippy::zero_divided_by_zero`, flagging explicit `0.0 / 0.0`-style NaN construction while avoiding unrelated equal-op noise. The source currently has 21 lines and 606 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Important test surface: main-level numeric expressions and lint attributes. Named items include function `main`. Active Clippy lint markers found: `clippy::eq_op`, `clippy::zero_divided_by_zero`.

## Control Flow
Compiletest compiles the fixture with the crate-level lint attributes/directives, Clippy walks the example expressions, and comments such as `~` annotations mark the lines where diagnostics should appear. The `main` function and helper modules intentionally mix lint-positive and lint-negative examples so regressions show up as changed UI output.

## Dependencies
only the Rust compiler, Clippy lint driver, and compiletest UI harness.

## Integration Points
Lives under `src/tools/clippy/tests/ui`, so it is consumed by Clippy compiletest UI suites and compared with generated `.stderr`/`.fixed` expectations maintained beside the test tree.

## Risks
The fixture is sensitive to type inference, macro span classification, MSRV/edition gates, and diagnostic wording. A change in Rust formatting, iterator, pointer, or process APIs can make previously fixable suggestions invalid or alter expected spans.

## Test/Build Signals
validated by Clippy UI testing against expected diagnostics and stderr snapshots. Relevant directives/attributes include: #[allow(unused_variables, clippy::eq_op)]; #[warn(clippy::zero_divided_by_zero)].
