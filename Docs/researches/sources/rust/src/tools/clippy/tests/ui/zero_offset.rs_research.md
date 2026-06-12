# Research: sources/rust/src/tools/clippy/tests/ui/zero_offset.rs

## Purpose
Checks zero pointer-offset patterns where offsetting by zero is redundant and can be replaced by the original pointer. The source currently has 46 lines and 893 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Important test surface: raw pointer offset calls, borrow-as-pointer allowances, and literal offset handling. Named items include function `main`. Active Clippy lint markers found: `clippy::borrow_as_ptr`, `clippy::ptr_offset_by_literal`.

## Control Flow
Compiletest compiles the fixture with the crate-level lint attributes/directives, Clippy walks the example expressions, and comments such as `~` annotations mark the lines where diagnostics should appear. The `main` function and helper modules intentionally mix lint-positive and lint-negative examples so regressions show up as changed UI output.

## Dependencies
only the Rust compiler, Clippy lint driver, and compiletest UI harness.

## Integration Points
Lives under `src/tools/clippy/tests/ui`, so it is consumed by Clippy compiletest UI suites and compared with generated `.stderr`/`.fixed` expectations maintained beside the test tree.

## Risks
The fixture is sensitive to type inference, macro span classification, MSRV/edition gates, and diagnostic wording. A change in Rust formatting, iterator, pointer, or process APIs can make previously fixable suggestions invalid or alter expected spans.

## Test/Build Signals
validated by Clippy UI testing against expected diagnostics and stderr snapshots. Relevant directives/attributes include: #[allow(clippy::borrow_as_ptr, clippy::ptr_offset_by_literal)].
