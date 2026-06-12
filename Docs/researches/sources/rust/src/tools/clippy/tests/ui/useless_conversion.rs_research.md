# Research: sources/rust/src/tools/clippy/tests/ui/useless_conversion.rs

## Purpose
Covers `clippy::useless_conversion` for redundant `into`, `from`, `try_into`, and iterator conversions across generic and concrete contexts. The source currently has 506 lines and 14061 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Important test surface: generic functions, `IntoIterator`, arrays, `ControlFlow`, type aliases, question-mark propagation, macro expansion, trait-bound inference, and regression modules for historical issues. Named items include function `test_generic`, function `test_generic2`, function `test_questionmark`, function `test_issue_3913`, function `dont_lint_on_type_alias`, function `dont_lint_into_iter_on_immutable_local_implementing_iterator_in_expr`, function `lint_into_iter_on_mutable_local_implementing_iterator_in_expr`, function `lint_into_iter_on_expr_implementing_iterator`, function `lint_into_iter_on_expr_implementing_iterator_2`, function `lint_into_iter_on_const_implementing_iterator`, function `lint_into_iter_on_const_implementing_iterator_2`, function `next`, function `dont_lint_into_iter_on_copy_iter`, function `dont_lint_into_iter_on_static_copy_iter`. Active Clippy lint markers found: `clippy::into_iter_on_ref`, `clippy::needless_ifs`, `clippy::never_loop`, `clippy::unnecessary_wraps`, `clippy::useless_conversion`.

## Control Flow
Compiletest compiles the fixture with the crate-level lint attributes/directives, Clippy walks the example expressions, and comments such as `~` annotations mark the lines where diagnostics should appear. The `main` function and helper modules intentionally mix lint-positive and lint-negative examples so regressions show up as changed UI output.

## Dependencies
standard library APIs used by the examples; local macros that verify span and expansion behavior.

## Integration Points
Lives under `src/tools/clippy/tests/ui`, so it is consumed by Clippy compiletest UI suites and compared with generated `.stderr`/`.fixed` expectations maintained beside the test tree.

## Risks
The fixture is sensitive to type inference, macro span classification, MSRV/edition gates, and diagnostic wording. A change in Rust formatting, iterator, pointer, or process APIs can make previously fixable suggestions invalid or alter expected spans.

## Test/Build Signals
validated by Clippy UI testing against expected diagnostics and stderr snapshots. Relevant directives/attributes include: #![deny(clippy::useless_conversion)]; #![allow(clippy::into_iter_on_ref)]; #![allow(clippy::needless_ifs, clippy::unnecessary_wraps, unused)]; #![allow(static_mut_refs)]; #[allow(clippy::useless_conversion)]; #![allow(clippy::never_loop)].
