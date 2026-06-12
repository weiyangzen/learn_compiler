# Research: sources/rust/src/tools/clippy/tests/ui/useless_vec_unfixable.rs

## Purpose
Captures `clippy::useless_vec` cases where the lint can detect unnecessary vector allocation but rustfix suggestions are intentionally disabled. The source currently has 14 lines and 385 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Important test surface: a small function-level fixture marked `//@no-rustfix`/`//@no-rustfix: no suggestions`. Named items include function `foo`, function `main`. Active Clippy lint markers found: `clippy::useless_vec`.

## Control Flow
Compiletest compiles the fixture with the crate-level lint attributes/directives, Clippy walks the example expressions, and comments such as `~` annotations mark the lines where diagnostics should appear. The `main` function and helper modules intentionally mix lint-positive and lint-negative examples so regressions show up as changed UI output.

## Dependencies
only the Rust compiler, Clippy lint driver, and compiletest UI harness.

## Integration Points
Lives under `src/tools/clippy/tests/ui`, so it is consumed by Clippy compiletest UI suites and compared with generated `.stderr`/`.fixed` expectations maintained beside the test tree.

## Risks
The fixture is sensitive to type inference, macro span classification, MSRV/edition gates, and diagnostic wording. A change in Rust formatting, iterator, pointer, or process APIs can make previously fixable suggestions invalid or alter expected spans.

## Test/Build Signals
marked `//@no-rustfix`, so diagnostics are expected but automatic suggestion application is not. Relevant directives/attributes include: //@no-rustfix: no suggestions; #![warn(clippy::useless_vec)].
