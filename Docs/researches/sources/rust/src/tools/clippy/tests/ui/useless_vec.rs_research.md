# Research: sources/rust/src/tools/clippy/tests/ui/useless_vec.rs

## Purpose
Exercises `clippy::useless_vec` where array or slice values can replace heap-allocated `Vec` construction without losing required semantics. The source currently has 251 lines and 5525 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Important test surface: slice-taking APIs, mutable slices, Vec-taking APIs that must not lint, macro expansions, `Rc` clone cases, MSRV gates, and issue regression functions. Named items include function `on_slice`, function `on_mut_slice`, function `on_vec`, function `on_mut_vec`, function `length`, function `main`, function `issue11075`, function `above`, function `below`, function `func_needing_vec`, function `func_not_needing_vec`, function `issue11861`, function `f2`, function `f`. Active Clippy lint markers found: `clippy::msrv`, `clippy::never_loop`, `clippy::nonstandard_macro_braces`, `clippy::ptr_arg`, `clippy::rc_clone_in_vec_init`, `clippy::useless_vec`.

## Control Flow
Compiletest compiles the fixture with the crate-level lint attributes/directives, Clippy walks the example expressions, and comments such as `~` annotations mark the lines where diagnostics should appear. The `main` function and helper modules intentionally mix lint-positive and lint-negative examples so regressions show up as changed UI output.

## Dependencies
standard library APIs used by the examples; local macros that verify span and expansion behavior.

## Integration Points
Lives under `src/tools/clippy/tests/ui`, so it is consumed by Clippy compiletest UI suites and compared with generated `.stderr`/`.fixed` expectations maintained beside the test tree.

## Risks
The fixture is sensitive to type inference, macro span classification, MSRV/edition gates, and diagnostic wording. A change in Rust formatting, iterator, pointer, or process APIs can make previously fixable suggestions invalid or alter expected spans.

## Test/Build Signals
validated by Clippy UI testing against expected diagnostics and stderr snapshots. Relevant directives/attributes include: #![warn(clippy::useless_vec)]; #[allow(clippy::ptr_arg)]; #[allow(clippy::nonstandard_macro_braces)] // not an `expect` as it will only lint _before_ the fix; #[allow(clippy::rc_clone_in_vec_init)]; #[allow(clippy::never_loop)]; #[clippy::msrv = "1.53"]; #[clippy::msrv = "1.52"].
