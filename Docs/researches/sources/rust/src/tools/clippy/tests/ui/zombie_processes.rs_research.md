# Research: sources/rust/src/tools/clippy/tests/ui/zombie_processes.rs

## Purpose
Tests `clippy::zombie_processes`, warning when spawned child processes may be dropped without `wait`/`kill` handling. The source currently has 210 lines and 4965 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Important test surface: `std::process::Command`/`Child`/`ExitStatus`, branches, returns, helper functions, structs, closures, explicit expectations, and IO-result regressions. Named items include function `main`, function `process_child`, function `return_wait`, function `do_something`, function `foo`, function `issue14911`, struct `S`, module `issue14677`. Active Clippy lint markers found: `clippy::if_same_then_else`, `clippy::ifs_same_cond`, `clippy::needless_return`, `clippy::zombie_processes`.

## Control Flow
Compiletest compiles the fixture with the crate-level lint attributes/directives, Clippy walks the example expressions, and comments such as `~` annotations mark the lines where diagnostics should appear. The `main` function and helper modules intentionally mix lint-positive and lint-negative examples so regressions show up as changed UI output.

## Dependencies
standard library APIs used by the examples.

## Integration Points
Lives under `src/tools/clippy/tests/ui`, so it is consumed by Clippy compiletest UI suites and compared with generated `.stderr`/`.fixed` expectations maintained beside the test tree.

## Risks
The fixture is sensitive to type inference, macro span classification, MSRV/edition gates, and diagnostic wording. A change in Rust formatting, iterator, pointer, or process APIs can make previously fixable suggestions invalid or alter expected spans.

## Test/Build Signals
validated by Clippy UI testing against expected diagnostics and stderr snapshots. Relevant directives/attributes include: #![warn(clippy::zombie_processes)]; #![allow(clippy::if_same_then_else, clippy::ifs_same_cond, clippy::needless_return)]; #[expect(clippy::zombie_processes)].
