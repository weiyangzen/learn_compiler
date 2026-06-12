# Research: sources/rust/src/tools/clippy/tests/ui/zero_repeat_side_effects.rs

## Purpose
Exercises `clippy::zero_repeat_side_effects`, warning when `[expr; 0]` or similar zero repetitions still contain side-effectful expressions. The source currently has 126 lines and 2458 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Important test surface: function calls with prints, macros for lengths, array/vec contexts, diverging/no-effect interactions, constructors, generic slices, and regression cases. Named items include function `f`, function `main`, function `issue_13110`, function `new`, function `issue_14681`, function `foo`, function `issue_15824`, struct `S`. Active Clippy lint markers found: `clippy::needless_late_init`, `clippy::no_effect`, `clippy::single_match`, `clippy::unnecessary_operation`, `clippy::useless_vec`, `clippy::zero_repeat_side_effects`.

## Control Flow
Compiletest compiles the fixture with the crate-level lint attributes/directives, Clippy walks the example expressions, and comments such as `~` annotations mark the lines where diagnostics should appear. The `main` function and helper modules intentionally mix lint-positive and lint-negative examples so regressions show up as changed UI output.

## Dependencies
local macros that verify span and expansion behavior.

## Integration Points
Lives under `src/tools/clippy/tests/ui`, so it is consumed by Clippy compiletest UI suites and compared with generated `.stderr`/`.fixed` expectations maintained beside the test tree.

## Risks
The fixture is sensitive to type inference, macro span classification, MSRV/edition gates, and diagnostic wording. A change in Rust formatting, iterator, pointer, or process APIs can make previously fixable suggestions invalid or alter expected spans.

## Test/Build Signals
validated by Clippy UI testing against expected diagnostics and stderr snapshots. Relevant directives/attributes include: #![warn(clippy::zero_repeat_side_effects)]; #![allow(; clippy::unnecessary_operation,; clippy::useless_vec,; clippy::needless_late_init,; clippy::single_match,; clippy::no_effect // only fires _after_ the fix.
