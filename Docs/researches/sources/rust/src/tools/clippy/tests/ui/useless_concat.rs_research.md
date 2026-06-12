# Research: sources/rust/src/tools/clippy/tests/ui/useless_concat.rs

## Purpose
Tests `clippy::useless_concat`, ensuring `concat!` with a single literal is detected while useful literal concatenation and proc-macro spans are handled correctly. The source currently has 41 lines and 1215 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Important test surface: the local `my_concat!` macro, external proc-macro helpers, and `println!` format contexts. Named items include function `main`. Active Clippy lint markers found: `clippy::print_literal`, `clippy::useless_concat`.

## Control Flow
Compiletest compiles the fixture with the crate-level lint attributes/directives, Clippy walks the example expressions, and comments such as `~` annotations mark the lines where diagnostics should appear. The `main` function and helper modules intentionally mix lint-positive and lint-negative examples so regressions show up as changed UI output.

## Dependencies
auxiliary test crate/proc-macro support named by compiletest directives; local macros that verify span and expansion behavior.

## Integration Points
Lives under `src/tools/clippy/tests/ui`, so it is consumed by Clippy compiletest UI suites and compared with generated `.stderr`/`.fixed` expectations maintained beside the test tree.

## Risks
The fixture is sensitive to type inference, macro span classification, MSRV/edition gates, and diagnostic wording. A change in Rust formatting, iterator, pointer, or process APIs can make previously fixable suggestions invalid or alter expected spans.

## Test/Build Signals
validated by Clippy UI testing against expected diagnostics and stderr snapshots. Relevant directives/attributes include: //@aux-build:proc_macros.rs; #![warn(clippy::useless_concat)]; #![allow(clippy::print_literal)].
