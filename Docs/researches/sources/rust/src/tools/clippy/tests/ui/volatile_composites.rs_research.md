# Research: sources/rust/src/tools/clippy/tests/ui/volatile_composites.rs

## Purpose
Covers `clippy::volatile_composites`, warning on volatile reads/writes of composite types where volatile semantics are likely misleading. The source currently has 221 lines and 6000 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Important test surface: structs, wrappers, transparent-like newtypes, pointers, enums, arrays, SIMD, zero-sized/primitive exceptions, and custom methods named like volatile APIs. Named items include function `write_volatile`, function `main`, function `do_device_write`, struct `MyDevRegisters`, struct `Wrapper`, struct `NonNull`, struct `Empty`, enum `PlainEnum`, enum `U32Enum`, enum `CEnum`, enum `SumType`, enum `ReprSumType`. Active Clippy lint markers found: `clippy::volatile_composites`.

## Control Flow
Compiletest compiles the fixture with the crate-level lint attributes/directives, Clippy walks the example expressions, and comments such as `~` annotations mark the lines where diagnostics should appear. The `main` function and helper modules intentionally mix lint-positive and lint-negative examples so regressions show up as changed UI output.

## Dependencies
standard library APIs used by the examples.

## Integration Points
Lives under `src/tools/clippy/tests/ui`, so it is consumed by Clippy compiletest UI suites and compared with generated `.stderr`/`.fixed` expectations maintained beside the test tree.

## Risks
The fixture is sensitive to type inference, macro span classification, MSRV/edition gates, and diagnostic wording. A change in Rust formatting, iterator, pointer, or process APIs can make previously fixable suggestions invalid or alter expected spans.

## Test/Build Signals
validated by Clippy UI testing against expected diagnostics and stderr snapshots. Relevant directives/attributes include: #![feature(ptr_metadata)]; #![feature(portable_simd)]; #![warn(clippy::volatile_composites)].
