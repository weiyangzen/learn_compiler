# Research: sources/rust/tests/codegen-units/partitioning/auxiliary/cgu_generic_function.rs

## Purpose
- Codegen-unit partitioning test that checks how functions, statics, generics, drop glue, and inlined items are assigned to CGUs.
- Source has 37 lines and lives in `sources/rust/tests/codegen-units/partitioning/auxiliary`.
- Extracted 7 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `foo`: public function declared as `pub fn foo<T>(x: T) -> (T, u32, i8)`.
- `bar`: function declared as `fn bar<T>(x: T) -> (T, Struct)`.
- `exported_and_generic`: public function declared as `pub fn exported_and_generic<T>(x: T) -> T`.
- `exported_but_not_generic`: public function declared as `pub fn exported_but_not_generic(x: i32) -> i64`.
- `not_exported_and_not_generic`: function declared as `fn not_exported_and_not_generic(x: u32) -> u64`.
- `Struct`: data type declared as `struct Struct(u32)`.
- `F`: compile-time/global item declared as `pub static F: fn(u32) -> u32 = exported_and_generic::<u32>;`.

## Control Flow
- The file is primarily a compile/codegen fixture; individual exported or private functions are compiled so test annotations can match their generated artifacts.

## Dependencies
- No explicit imports, auxiliary crates, or compile flags were detected in this file.

## Integration Points
- Integration is limited to rustc compiling this isolated fixture under the listed compiletest directives.

## Risks
- CGU item expectations are brittle against inlining, monomorphization, symbol naming, and partitioning algorithm changes.

## Test/Build Signals
- The main signal is successful compilation/type checking of the isolated fixture under the Rust test harness.
