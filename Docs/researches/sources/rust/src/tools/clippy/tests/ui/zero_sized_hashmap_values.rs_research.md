# Research: sources/rust/src/tools/clippy/tests/ui/zero_sized_hashmap_values.rs

## Purpose
HashMap companion for `clippy::zero_sized_map_values`, checking `HashMap<K, ()>` and zero-sized value edge cases. The source currently has 112 lines and 2715 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Important test surface: `HashMap`, unit-valued APIs, associated types, empty enums, recursive references, and issue regressions. Named items include function `produce_output`, function `weird_map`, function `ok`, function `not_ok`, function `test`, function `test2`, function `issue14822`, function `issue15429`, function `main`, struct `Test`, struct `S`, struct `E`, enum `TestEnum`, trait `TestTrait`. Active Clippy lint markers found: `clippy::zero_sized_map_values`.

## Control Flow
Compiletest compiles the fixture with the crate-level lint attributes/directives, Clippy walks the example expressions, and comments such as `~` annotations mark the lines where diagnostics should appear. The `main` function and helper modules intentionally mix lint-positive and lint-negative examples so regressions show up as changed UI output.

## Dependencies
standard library APIs used by the examples.

## Integration Points
Lives under `src/tools/clippy/tests/ui`, so it is consumed by Clippy compiletest UI suites and compared with generated `.stderr`/`.fixed` expectations maintained beside the test tree.

## Risks
The fixture is sensitive to type inference, macro span classification, MSRV/edition gates, and diagnostic wording. A change in Rust formatting, iterator, pointer, or process APIs can make previously fixable suggestions invalid or alter expected spans.

## Test/Build Signals
validated by Clippy UI testing against expected diagnostics and stderr snapshots. Relevant directives/attributes include: #![warn(clippy::zero_sized_map_values)].
