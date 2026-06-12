# Research: sources/rust/src/tools/clippy/tests/ui/wrong_self_convention.rs

## Purpose
Primary fixture for `clippy::wrong_self_convention`, checking method receiver conventions for names starting with `as_`, `to_`, `into_`, `from_`, and `is_`. The source currently has 251 lines and 5346 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Important test surface: many impls/traits, Copy and non-Copy receivers, smart pointer receivers, macros, extension traits, issue modules, and allowed exceptions. Named items include function `main`, function `as_i32`, function `as_u32`, function `into_i32`, function `is_i32`, function `is_u32`, function `to_i32`, function `from_i32`, function `as_i64`, function `into_i64`, function `is_i64`, function `to_i64`, function `from_i64`, function `from_cake`. Active Clippy lint markers found: `clippy::boxed_local`, `clippy::wrong_self_convention`.

## Control Flow
Compiletest compiles the fixture with the crate-level lint attributes/directives, Clippy walks the example expressions, and comments such as `~` annotations mark the lines where diagnostics should appear. The `main` function and helper modules intentionally mix lint-positive and lint-negative examples so regressions show up as changed UI output.

## Dependencies
standard library APIs used by the examples.

## Integration Points
Lives under `src/tools/clippy/tests/ui`, so it is consumed by Clippy compiletest UI suites and compared with generated `.stderr`/`.fixed` expectations maintained beside the test tree.

## Risks
The fixture is sensitive to type inference, macro span classification, MSRV/edition gates, and diagnostic wording. A change in Rust formatting, iterator, pointer, or process APIs can make previously fixable suggestions invalid or alter expected spans.

## Test/Build Signals
validated by Clippy UI testing against expected diagnostics and stderr snapshots. Relevant directives/attributes include: #![warn(clippy::wrong_self_convention)]; #![allow(dead_code)]; #[allow(clippy::wrong_self_convention)]; #[allow(clippy::boxed_local)]; #[allow(clippy::wrong_self_convention)]; #[allow(clippy::wrong_self_convention)]; #[allow(clippy::wrong_self_convention)].
