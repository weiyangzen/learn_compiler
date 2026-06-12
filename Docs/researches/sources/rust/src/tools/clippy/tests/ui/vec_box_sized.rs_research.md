# Research: sources/rust/src/tools/clippy/tests/ui/vec_box_sized.rs

## Purpose
Tests `clippy::vec_box`-style detection for `Vec<Box<T>>` when `T` is sized and boxing is unnecessary, including allocator-aware forms. The source currently has 99 lines and 2281 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Important test surface: sized/unsized/big structs, custom allocator implementations, nested vectors, module visibility, and closure-local cases. Named items include function `allocate`, function `deallocate`, function `allocator_global_defined_vec`, function `allocator_global_defined_box`, function `allocator_match`, function `allocator_mismatch`, function `allocator_mismatch_2`, function `f`, function `in_closure`, function `main`, struct `SizedStruct`, struct `UnsizedStruct`, struct `BigStruct`, struct `DummyAllocator`. Active Clippy lint markers found: none beyond file-level expectations.

## Control Flow
Compiletest compiles the fixture with the crate-level lint attributes/directives, Clippy walks the example expressions, and comments such as `~` annotations mark the lines where diagnostics should appear. The `main` function and helper modules intentionally mix lint-positive and lint-negative examples so regressions show up as changed UI output.

## Dependencies
standard library APIs used by the examples.

## Integration Points
Lives under `src/tools/clippy/tests/ui`, so it is consumed by Clippy compiletest UI suites and compared with generated `.stderr`/`.fixed` expectations maintained beside the test tree.

## Risks
The fixture is sensitive to type inference, macro span classification, MSRV/edition gates, and diagnostic wording. A change in Rust formatting, iterator, pointer, or process APIs can make previously fixable suggestions invalid or alter expected spans.

## Test/Build Signals
marked `//@no-rustfix`, so diagnostics are expected but automatic suggestion application is not. Relevant directives/attributes include: //@no-rustfix; #![allow(dead_code)]; #![feature(allocator_api)].
