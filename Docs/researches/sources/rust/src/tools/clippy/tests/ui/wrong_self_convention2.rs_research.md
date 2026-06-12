# Research: sources/rust/src/tools/clippy/tests/ui/wrong_self_convention2.rs

## Purpose
Additional regression coverage for `clippy::wrong_self_convention`, especially trait methods, associated constructors, endian-style names, Pin receivers, and mutability edge cases. The source currently has 119 lines and 2177 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Important test surface: trait impls, `from_be`, `from_be_self`, `as_byte_slice`, `Pin<&Self>`, `Pin<&mut Self>`, and issue modules. Named items include function `main`, function `to_thing`, function `to_u64`, function `from_usize`, function `from_be`, function `from_be_self`, function `as_byte_slice`, function `into_inner`, function `deref`, function `as_mut`, function `as_other_thingy`, function `is_other_thingy`, function `to_mut`, function `to_other_thingy`. Active Clippy lint markers found: `clippy::wrong_self_convention`.

## Control Flow
Compiletest compiles the fixture with the crate-level lint attributes/directives, Clippy walks the example expressions, and comments such as `~` annotations mark the lines where diagnostics should appear. The `main` function and helper modules intentionally mix lint-positive and lint-negative examples so regressions show up as changed UI output.

## Dependencies
standard library APIs used by the examples.

## Integration Points
Lives under `src/tools/clippy/tests/ui`, so it is consumed by Clippy compiletest UI suites and compared with generated `.stderr`/`.fixed` expectations maintained beside the test tree.

## Risks
The fixture is sensitive to type inference, macro span classification, MSRV/edition gates, and diagnostic wording. A change in Rust formatting, iterator, pointer, or process APIs can make previously fixable suggestions invalid or alter expected spans.

## Test/Build Signals
validated by Clippy UI testing against expected diagnostics and stderr snapshots. Relevant directives/attributes include: #![warn(clippy::wrong_self_convention)]; #![allow(dead_code)].
