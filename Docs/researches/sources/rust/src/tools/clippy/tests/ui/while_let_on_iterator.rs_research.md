# Research: sources/rust/src/tools/clippy/tests/ui/while_let_on_iterator.rs

## Purpose
Large regression fixture for `clippy::while_let_on_iterator`, preferring `for` loops for `while let Some(..) = iter.next()` when iterator use remains safe. The source currently has 605 lines and 14786 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Important test surface: refutable patterns, nested loops, HashSet examples, field iterators, custom deref, closures, trait methods, use-after-iteration, and borrow/reborrow edge cases. Named items include function `base`, function `refutable`, function `refutable2`, function `nested_loops`, function `issue1121`, function `issue2965`, function `issue3670`, function `issue1654`, function `issue6491`, function `issue6231`, function `issue1924`, function `f`, function `f2`, function `f3`. Active Clippy lint markers found: `clippy::equatable_if_let`, `clippy::manual_find`, `clippy::never_loop`, `clippy::redundant_closure_call`, `clippy::single_range_in_vec_init`, `clippy::uninlined_format_args`, `clippy::useless_vec`, `clippy::while_let_on_iterator`.

## Control Flow
Compiletest compiles the fixture with the crate-level lint attributes/directives, Clippy walks the example expressions, and comments such as `~` annotations mark the lines where diagnostics should appear. The `main` function and helper modules intentionally mix lint-positive and lint-negative examples so regressions show up as changed UI output.

## Dependencies
standard library APIs used by the examples.

## Integration Points
Lives under `src/tools/clippy/tests/ui`, so it is consumed by Clippy compiletest UI suites and compared with generated `.stderr`/`.fixed` expectations maintained beside the test tree.

## Risks
The fixture is sensitive to type inference, macro span classification, MSRV/edition gates, and diagnostic wording. A change in Rust formatting, iterator, pointer, or process APIs can make previously fixable suggestions invalid or alter expected spans.

## Test/Build Signals
validated by Clippy UI testing against expected diagnostics and stderr snapshots. Relevant directives/attributes include: #![warn(clippy::while_let_on_iterator)]; #![allow(dead_code, unreachable_code, unused_mut)]; #![allow(; clippy::equatable_if_let,; clippy::manual_find,; clippy::never_loop,; clippy::redundant_closure_call,; clippy::single_range_in_vec_init,.
