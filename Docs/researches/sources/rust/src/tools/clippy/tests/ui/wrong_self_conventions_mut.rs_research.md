# Research: sources/rust/src/tools/clippy/tests/ui/wrong_self_conventions_mut.rs

## Purpose
Focused mutability fixture for `clippy::wrong_self_convention`, checking that `_mut` suffixes and `&mut self` receivers are interpreted correctly. The source currently has 33 lines and 809 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Important test surface: a small issue module with `to_many`/`to_many_mut` methods. Named items include function `main`, function `to_many`, function `to_many_mut`, enum `Test`, module `issue6758`. Active Clippy lint markers found: `clippy::wrong_self_convention`.

## Control Flow
Compiletest compiles the fixture with the crate-level lint attributes/directives, Clippy walks the example expressions, and comments such as `~` annotations mark the lines where diagnostics should appear. The `main` function and helper modules intentionally mix lint-positive and lint-negative examples so regressions show up as changed UI output.

## Dependencies
only the Rust compiler, Clippy lint driver, and compiletest UI harness.

## Integration Points
Lives under `src/tools/clippy/tests/ui`, so it is consumed by Clippy compiletest UI suites and compared with generated `.stderr`/`.fixed` expectations maintained beside the test tree.

## Risks
The fixture is sensitive to type inference, macro span classification, MSRV/edition gates, and diagnostic wording. A change in Rust formatting, iterator, pointer, or process APIs can make previously fixable suggestions invalid or alter expected spans.

## Test/Build Signals
validated by Clippy UI testing against expected diagnostics and stderr snapshots. Relevant directives/attributes include: #![warn(clippy::wrong_self_convention)]; #![allow(dead_code)].
