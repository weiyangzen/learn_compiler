# Research: sources/rust/src/tools/clippy/tests/ui/vec_init_then_push.rs

## Purpose
Checks `clippy::vec_init_then_push` for sequences that create an empty vector and immediately push known values that could be written as `vec![...]`. The source currently has 128 lines and 2208 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Important test surface: straight-line pushes, capacity setup, conditional pushes, edits after push, large start cases, returned vectors, and non-rustfix marking. Named items include function `main`, function `no_lint`, function `_from_iter`, function `_cond_push`, function `_push_then_edit`, function `_cond_push_with_large_start`, function `f`. Active Clippy lint markers found: `clippy::vec_init_then_push`.

## Control Flow
Compiletest compiles the fixture with the crate-level lint attributes/directives, Clippy walks the example expressions, and comments such as `~` annotations mark the lines where diagnostics should appear. The `main` function and helper modules intentionally mix lint-positive and lint-negative examples so regressions show up as changed UI output.

## Dependencies
only the Rust compiler, Clippy lint driver, and compiletest UI harness.

## Integration Points
Lives under `src/tools/clippy/tests/ui`, so it is consumed by Clippy compiletest UI suites and compared with generated `.stderr`/`.fixed` expectations maintained beside the test tree.

## Risks
The fixture is sensitive to type inference, macro span classification, MSRV/edition gates, and diagnostic wording. A change in Rust formatting, iterator, pointer, or process APIs can make previously fixable suggestions invalid or alter expected spans.

## Test/Build Signals
marked `//@no-rustfix`, so diagnostics are expected but automatic suggestion application is not. Relevant directives/attributes include: #![allow(unused_variables)]; #![warn(clippy::vec_init_then_push)]; //@no-rustfix.
