# Research: sources/rust/tests/ui/const-generics/generic_const_exprs/const_kind_expr/relate_ty_with_infer_2.rs

## Purpose
This Rust UI test exercises generic const expression well-formedness and evaluation. The file is scoped to `sources/rust/tests/ui/const-generics/generic_const_exprs/const_kind_expr` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: check-pass test; it is expected to type-check without codegen.
Harness directives visible in the source: //@ check-pass

## Important APIs/Data Structures
Primary declarations and items:
- `line 6: pub struct Equal<const T: usize, const R: usize>();`
- `line 7: pub trait True {}`
- `line 8: impl<const T: usize> True for Equal<T, T> {}`
- `line 11: pub struct Id<'id>(PhantomData<fn(&'id ()) -> &'id ()>);`
- `line 12: pub struct Guard<'id>(Id<'id>);`
- `line 13: fn make_guard<'id>(i: &'id Id<'id>) -> Guard<'id> {`
- `line 17: impl<'id> Into<Id<'id>> for Guard<'id> {`
- `line 18: fn into(self) -> Id<'id> {`
- `line 23: pub struct Arena<'life> {`
- `line 30: pub struct Item<'life, T> {`
- `line 36: pub struct Token<'life, 'borrow, 'compact, 'reborrow, T>`
- `line 48: impl<'life> Arena<'life> {`
- Additional declarations are present (22 more), but the key surface is summarized above.
Compiler feature gates used: `generic_const_exprs`
Const-generic constructs worth tracking:
- const generic arguments: `<const T: usize, const R: usize>`; `<const T: usize>`; `<{ core::mem::size_of::<T>`; `::<U>`
- where bounds: `where 'life: 'reborrow, T: Tokenize<'life, 'borrow, 'compact, 'reborrow>,`; `where T: Tokenize<'life, 'borrow, 'compact, 'reborrow, Untokenized = U>, T::Untokenized: Tokenize<'life, 'borrow, 'compact, 'reborrow>, Equal<`; `where 'compact: 'borrow, 'life: 'reborrow, 'life: 'borrow, 'life: 'compact,`
- associated constants: `::P`; `<T as Tokenize>::T`; `::N`; `::T`; `::U`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Runtime checks or assertions appear in the source, so run-pass behavior also validates the computed values after monomorphization.

## Dependencies
Source-level dependencies and harness links:
- `use std::marker::PhantomData`
The test references standard/core library items, usually for marker traits, intrinsics, pointer/reference forms, or compile-time size/alignment expressions.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.
- generic const expression normalization is sensitive to param-env and solver changes.

## Test/Build Signals
- Harness expectation: check-pass test; it is expected to type-check without codegen.
- Source size: 151 lines; expected diagnostic markers: 0; explicit directives: 1.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- The primary signal is successful checking/building/running under the UI harness configuration.
