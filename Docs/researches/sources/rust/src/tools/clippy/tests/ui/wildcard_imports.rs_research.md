# Research: sources/rust/src/tools/clippy/tests/ui/wildcard_imports.rs

## Purpose
Edition 2015 fixture for `clippy::wildcard_imports`, distinguishing problematic glob imports from prelude-like or self-import exceptions. The source currently has 301 lines and 6099 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Important test surface: auxiliary helper crate, crate modules, `std::io::prelude::*`, external preludes, unused import lint interaction, and module/function/struct imports. Named items include function `read`, function `foo`, function `multi_foo`, function `multi_bar`, function `multi_baz`, function `dummy`, function `does_not_lint`, function `does_lint`, function `main`, function `test_intern`, function `test_extern`, function `test_inner_nested`, function `test_extern_reexported`, function `exported`. Active Clippy lint markers found: `clippy::let_unit_value`, `clippy::unnecessary_wraps`, `clippy::wildcard_imports`.

## Control Flow
Compiletest compiles the fixture with the crate-level lint attributes/directives, Clippy walks the example expressions, and comments such as `~` annotations mark the lines where diagnostics should appear. The `main` function and helper modules intentionally mix lint-positive and lint-negative examples so regressions show up as changed UI output.

## Dependencies
standard library APIs used by the examples; auxiliary test crate/proc-macro support named by compiletest directives; local macros that verify span and expansion behavior.

## Integration Points
Lives under `src/tools/clippy/tests/ui`, so it is consumed by Clippy compiletest UI suites and compared with generated `.stderr`/`.fixed` expectations maintained beside the test tree.

## Risks
The fixture is sensitive to type inference, macro span classification, MSRV/edition gates, and diagnostic wording. A change in Rust formatting, iterator, pointer, or process APIs can make previously fixable suggestions invalid or alter expected spans.

## Test/Build Signals
compiletest runs it under an explicit edition directive. Relevant directives/attributes include: //@edition:2015; //@aux-build:wildcard_imports_helper.rs; #![warn(clippy::wildcard_imports)]; #![allow(unused, clippy::unnecessary_wraps, clippy::let_unit_value)]; #![warn(unused_imports)]; #![allow(noop_method_call)].
