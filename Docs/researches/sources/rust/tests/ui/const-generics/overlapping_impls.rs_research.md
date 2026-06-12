# Research: sources/rust/tests/ui/const-generics/overlapping_impls.rs

## Purpose
This Rust UI test exercises const generics UI coverage. The file is scoped to `sources/rust/tests/ui/const-generics` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: check-pass test; it is expected to type-check without codegen.
Harness directives visible in the source: //@ check-pass

## Important APIs/Data Structures
Primary declarations and items:
- `line 8: struct Foo<const I: i32, const J: i32> {}`
- `line 10: const ONE: i32 = 1;`
- `line 11: const TWO: i32 = 2;`
- `line 13: impl<const I: i32> Foo<I, ONE> {`
- `line 14: pub fn foo() {}`
- `line 17: impl<const I: i32> Foo<I, TWO> {`
- `line 18: pub fn foo() {}`
- `line 22: pub struct Foo2<const P: Protocol, T> {`
- `line 27: pub enum Protocol {`
- `line 32: pub trait Bar {}`
- `line 34: impl<T> Bar for Foo2<{ Protocol::Variant1 }, T> {}`
- `line 35: impl<T> Bar for Foo2<{ Protocol::Variant2 }, T> {}`
- Additional declarations are present (1 more), but the key surface is summarized above.
Compiler feature gates used: `adt_const_params`, `generic_const_exprs`
Const-generic constructs worth tracking:
- const generic arguments: `<const I: i32, const J: i32>`; `<const I: i32>`; `<const P: Protocol, T>`; `<{ Protocol::Variant1 }, T>`; `<{ Protocol::Variant2 }, T>`
- associated constants: `::V`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.

## Dependencies
Source-level dependencies and harness links:
- `use std::marker::{ConstParamTy, PhantomData}`
The test references standard/core library items, usually for marker traits, intrinsics, pointer/reference forms, or compile-time size/alignment expressions.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.

## Test/Build Signals
- Harness expectation: check-pass test; it is expected to type-check without codegen.
- Source size: 37 lines; expected diagnostic markers: 0; explicit directives: 1.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- The primary signal is successful checking/building/running under the UI harness configuration.
