# Research: sources/rust/src/tools/clippy/tests/ui/while_let_loop.rs

## Purpose
Tests `clippy::while_let_loop`, suggesting `while let` when a `loop` plus `match`/`if let` repeatedly handles one pattern. The source currently has 276 lines and 5596 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Important test surface: loop/match forms, break values, mutex/refcell cases, sorted merge regression, let-assignment cases, and no-rustfix expectations. Named items include function `main`, function `issue771`, function `issue1017`, function `issue1948`, function `issue_7913`, function `issue_5715`, function `merge_sorted`, function `let_assign`, function `issue16378`, module `issue_362`. Active Clippy lint markers found: `clippy::never_loop`, `clippy::uninlined_format_args`, `clippy::while_let_loop`.

## Control Flow
Compiletest compiles the fixture with the crate-level lint attributes/directives, Clippy walks the example expressions, and comments such as `~` annotations mark the lines where diagnostics should appear. The `main` function and helper modules intentionally mix lint-positive and lint-negative examples so regressions show up as changed UI output.

## Dependencies
standard library APIs used by the examples.

## Integration Points
Lives under `src/tools/clippy/tests/ui`, so it is consumed by Clippy compiletest UI suites and compared with generated `.stderr`/`.fixed` expectations maintained beside the test tree.

## Risks
The fixture is sensitive to type inference, macro span classification, MSRV/edition gates, and diagnostic wording. A change in Rust formatting, iterator, pointer, or process APIs can make previously fixable suggestions invalid or alter expected spans.

## Test/Build Signals
marked `//@no-rustfix`, so diagnostics are expected but automatic suggestion application is not. Relevant directives/attributes include: #![warn(clippy::while_let_loop)]; #![allow(clippy::uninlined_format_args)]; //@no-rustfix; #[allow(clippy::never_loop)]; #[allow(clippy::never_loop)]; // should not trigger clippy::while_let_loop lint because break passes an expression.
