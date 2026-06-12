# Research: sources/rust/src/tools/clippy/tests/ui/{literal_string_with_formatting_args}.rs

## Purpose
Check-pass fixture for `clippy::literal_string_with_formatting_args`, guarding strings that visually contain formatting braces or arguments but are intended literals. The source currently has 48 lines and 1219 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Important test surface: crate-name override, allow-unused, literal string cases, and check-pass directive. Named items include function `another_bad`, function `main`. Active Clippy lint markers found: `clippy::literal_string_with_formatting_args`.

## Control Flow
Compiletest compiles the fixture with the crate-level lint attributes/directives, Clippy walks the example expressions, and comments such as `~` annotations mark the lines where diagnostics should appear. The `main` function and helper modules intentionally mix lint-positive and lint-negative examples so regressions show up as changed UI output.

## Dependencies
only the Rust compiler, Clippy lint driver, and compiletest UI harness.

## Integration Points
Lives under `src/tools/clippy/tests/ui`, so it is consumed by Clippy compiletest UI suites and compared with generated `.stderr`/`.fixed` expectations maintained beside the test tree.

## Risks
The fixture is sensitive to type inference, macro span classification, MSRV/edition gates, and diagnostic wording. A change in Rust formatting, iterator, pointer, or process APIs can make previously fixable suggestions invalid or alter expected spans.

## Test/Build Signals
marked `//@check-pass`, so the fixture must compile without diagnostics beyond expected lint allowances. Relevant directives/attributes include: //@check-pass; #![crate_name = "foo"]; #![allow(unused)]; #![warn(clippy::literal_string_with_formatting_args)].
