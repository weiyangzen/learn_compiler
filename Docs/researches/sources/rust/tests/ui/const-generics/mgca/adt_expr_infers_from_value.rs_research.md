# Research: sources/rust/tests/ui/const-generics/mgca/adt_expr_infers_from_value.rs

## Purpose
This Rust UI test exercises more generic const arguments and typed const argument syntax. The file is scoped to `sources/rust/tests/ui/const-generics/mgca` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: check-pass test; it is expected to type-check without codegen.
Harness directives visible in the source: //@ check-pass

## Important APIs/Data Structures
Primary declarations and items:
- `line 15: struct Foo<T> {`
- `line 19: type const WRAP<T: ConstParamTy_, const N: T>: Foo<T> = { Foo::<T> {`
- `line 23: fn main() {`
- `line 43: struct PC<T: ConstParamTy_, const N: T> { _0: PhantomData<T> }`
- `line 44: const PC<T: ConstParamTy_, const N: T>: PC<T, N> = PC { _0: PhantomData::<T> };`
Const-generic constructs worth tracking:
- const generic arguments: `<T: ConstParamTy_, const N: T>`; `::<T>`; `<_, { WRAP::<u8, const { 1 + 1 }>`; `::<_, { Foo::<u8>`
- associated constants: `::C`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.

## Dependencies
Source-level dependencies and harness links:
- `use std::marker::{PhantomData, ConstParamTy, ConstParamTy_}`
The test references standard/core library items, usually for marker traits, intrinsics, pointer/reference forms, or compile-time size/alignment expressions.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- const argument equality and typed const syntax can regress through parser, HIR lowering, or trait-solver changes.

## Test/Build Signals
- Harness expectation: check-pass test; it is expected to type-check without codegen.
- Source size: 44 lines; expected diagnostic markers: 0; explicit directives: 1.
- The primary signal is successful checking/building/running under the UI harness configuration.
