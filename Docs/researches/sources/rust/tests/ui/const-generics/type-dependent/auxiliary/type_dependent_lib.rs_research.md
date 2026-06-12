# Research: sources/rust/tests/ui/const-generics/type-dependent/auxiliary/type_dependent_lib.rs

## Purpose
This Rust UI test exercises type-dependent const generic expressions as an auxiliary cross-crate input. The file is scoped to `sources/rust/tests/ui/const-generics/type-dependent/auxiliary` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: UI test source; expected result is inferred by the Rust UI harness and adjacent stderr metadata.
No explicit `//@` harness directive appears in the source; the test is driven by the source shape and any companion UI expectation files.

## Important APIs/Data Structures
Primary declarations and items:
- `line 1: pub struct Struct<const N: usize>(());`
- `line 3: impl<const N: usize> Struct<N> {`
- `line 4: pub fn new() -> Self {`
- `line 8: pub fn same_ty<const M: usize>(&self) -> (usize, usize) {`
- `line 12: pub fn different_ty<const M: u8>(&self) -> (usize, u8) {`
- `line 16: pub fn containing_ty<T, const M: u8>(&self) -> (usize, u8) {`
- `line 20: pub fn we_have_to_go_deeper<const M: usize>(&self) -> Struct<M> {`
- `line 25: pub trait Foo {`
- `line 26: fn foo<const M: usize>(&self) -> usize;`
- `line 29: impl Foo for Struct<7> {`
- `line 30: fn foo<const M: usize>(&self) -> usize {`
Const-generic constructs worth tracking:
- const generic arguments: `<const N: usize>`; `<const M: usize>`; `<const M: u8>`; `<T, const M: u8>`; `::<T>`

## Control Flow
There is no meaningful runtime control flow beyond item definition and type checking. The harness mainly exercises parsing, lowering, trait solving, const-evaluatability, and diagnostics during compilation.

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.
The test references standard/core library items, usually for marker traits, intrinsics, pointer/reference forms, or compile-time size/alignment expressions.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- cross-crate metadata serialization can hide failures until the dependent test is built.

## Test/Build Signals
- Harness expectation: UI test source; expected result is inferred by the Rust UI harness and adjacent stderr metadata.
- Source size: 33 lines; expected diagnostic markers: 0; explicit directives: 0.
- The primary signal is successful checking/building/running under the UI harness configuration.
