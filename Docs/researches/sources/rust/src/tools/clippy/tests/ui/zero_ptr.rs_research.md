# Research: sources/rust/src/tools/clippy/tests/ui/zero_ptr.rs

## Purpose
Tests `clippy::zero_ptr`, recommending null pointer constructors instead of integer zero casts or literals for raw pointers. The source currently has 26 lines and 584 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Important test surface: const and mut pointer values, MSRV gates around `ptr::null`/`null_mut`, and function parameters that consume raw pointers. Named items include function `foo`, function `main`, function `in_const_context`. Active Clippy lint markers found: `clippy::msrv`.

## Control Flow
Compiletest compiles the fixture with the crate-level lint attributes/directives, Clippy walks the example expressions, and comments such as `~` annotations mark the lines where diagnostics should appear. The `main` function and helper modules intentionally mix lint-positive and lint-negative examples so regressions show up as changed UI output.

## Dependencies
only the Rust compiler, Clippy lint driver, and compiletest UI harness.

## Integration Points
Lives under `src/tools/clippy/tests/ui`, so it is consumed by Clippy compiletest UI suites and compared with generated `.stderr`/`.fixed` expectations maintained beside the test tree.

## Risks
The fixture is sensitive to type inference, macro span classification, MSRV/edition gates, and diagnostic wording. A change in Rust formatting, iterator, pointer, or process APIs can make previously fixable suggestions invalid or alter expected spans.

## Test/Build Signals
validated by Clippy UI testing against expected diagnostics and stderr snapshots. Relevant directives/attributes include: #[clippy::msrv = "1.23"]; #[clippy::msrv = "1.24"].
