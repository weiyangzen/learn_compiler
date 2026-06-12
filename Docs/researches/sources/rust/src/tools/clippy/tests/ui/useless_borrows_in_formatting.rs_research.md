# Research: sources/rust/src/tools/clippy/tests/ui/useless_borrows_in_formatting.rs

## Purpose
Exercises `clippy::useless_borrows_in_formatting` on formatting arguments where an extra `&` or `&&` can be removed without changing Display/Debug formatting. The source currently has 118 lines and 4804 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Important test surface: format strings, positional width/precision arguments, string slices, arrays, primitive values, field accesses, blocks, deref expressions, and macro-originated references. Named items include function `main`, struct `Wrap`, struct `WrapRef`. Active Clippy lint markers found: `clippy::useless_borrows_in_formatting`, `clippy::useless_format`.

## Control Flow
Compiletest compiles the fixture with the crate-level lint attributes/directives, Clippy walks the example expressions, and comments such as `~` annotations mark the lines where diagnostics should appear. The `main` function and helper modules intentionally mix lint-positive and lint-negative examples so regressions show up as changed UI output.

## Dependencies
local macros that verify span and expansion behavior.

## Integration Points
Lives under `src/tools/clippy/tests/ui`, so it is consumed by Clippy compiletest UI suites and compared with generated `.stderr`/`.fixed` expectations maintained beside the test tree.

## Risks
The fixture is sensitive to type inference, macro span classification, MSRV/edition gates, and diagnostic wording. A change in Rust formatting, iterator, pointer, or process APIs can make previously fixable suggestions invalid or alter expected spans.

## Test/Build Signals
validated by Clippy UI testing against expected diagnostics and stderr snapshots. Relevant directives/attributes include: #![warn(clippy::useless_borrows_in_formatting)]; #![allow(unused, clippy::useless_format)].
