# Research: sources/rust/src/tools/clippy/tests/ui/write_with_newline.rs

## Purpose
Exercises `clippy::write_with_newline`, preferring `writeln!` over `write!` when the format string ends in a newline. The source currently has 85 lines and 1721 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Important test surface: `write!` calls with simple and formatted trailing newlines plus counterexamples without final newline semantics. Named items include function `main`. Active Clippy lint markers found: `clippy::write_literal`, `clippy::write_with_newline`.

## Control Flow
Compiletest compiles the fixture with the crate-level lint attributes/directives, Clippy walks the example expressions, and comments such as `~` annotations mark the lines where diagnostics should appear. The `main` function and helper modules intentionally mix lint-positive and lint-negative examples so regressions show up as changed UI output.

## Dependencies
standard library APIs used by the examples; local macros that verify span and expansion behavior.

## Integration Points
Lives under `src/tools/clippy/tests/ui`, so it is consumed by Clippy compiletest UI suites and compared with generated `.stderr`/`.fixed` expectations maintained beside the test tree.

## Risks
The fixture is sensitive to type inference, macro span classification, MSRV/edition gates, and diagnostic wording. A change in Rust formatting, iterator, pointer, or process APIs can make previously fixable suggestions invalid or alter expected spans.

## Test/Build Signals
validated by Clippy UI testing against expected diagnostics and stderr snapshots. Relevant directives/attributes include: #![allow(clippy::write_literal)]; #![warn(clippy::write_with_newline)].
