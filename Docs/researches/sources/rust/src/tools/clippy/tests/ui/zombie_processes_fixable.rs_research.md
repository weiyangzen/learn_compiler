# Research: sources/rust/src/tools/clippy/tests/ui/zombie_processes_fixable.rs

## Purpose
Fixable subset for `clippy::zombie_processes`, validating suggestion output for straightforward spawned-child lifetimes. The source currently has 30 lines and 577 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Important test surface: `Command::spawn`, returned `Child` values, helper constructors, and simple main/non-main functions. Named items include function `main`, function `not_main`, function `spawn_proc`, function `spawn_proc_2`. Active Clippy lint markers found: `clippy::needless_return`, `clippy::zombie_processes`.

## Control Flow
Compiletest compiles the fixture with the crate-level lint attributes/directives, Clippy walks the example expressions, and comments such as `~` annotations mark the lines where diagnostics should appear. The `main` function and helper modules intentionally mix lint-positive and lint-negative examples so regressions show up as changed UI output.

## Dependencies
standard library APIs used by the examples.

## Integration Points
Lives under `src/tools/clippy/tests/ui`, so it is consumed by Clippy compiletest UI suites and compared with generated `.stderr`/`.fixed` expectations maintained beside the test tree.

## Risks
The fixture is sensitive to type inference, macro span classification, MSRV/edition gates, and diagnostic wording. A change in Rust formatting, iterator, pointer, or process APIs can make previously fixable suggestions invalid or alter expected spans.

## Test/Build Signals
validated by Clippy UI testing against expected diagnostics and stderr snapshots. Relevant directives/attributes include: #![warn(clippy::zombie_processes)]; #![allow(clippy::needless_return)].
