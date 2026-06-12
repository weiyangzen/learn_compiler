# Research: sources/rust/tests/ui/const-generics/invariant.rs

## Purpose
This Rust UI test exercises const generics UI coverage. The file is scoped to `sources/rust/tests/ui/const-generics` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
No explicit `//@` harness directive appears in the source; the test is driven by the source shape and any companion UI expectation files.

## Important APIs/Data Structures
Primary declarations and items:
- `line 5: trait SadBee {`
- `line 6: const ASSOC: usize;`
- `line 11: impl SadBee for for<'a> fn(&'a ()) {`
- `line 12: const ASSOC: usize = 0;`
- `line 14: impl SadBee for fn(&'static ()) {`
- `line 17: const ASSOC: usize = 100;`
- `line 20: struct Foo<T: SadBee>([u8; <T as SadBee>::ASSOC], PhantomData<T>)`
- `line 24: fn covariant(v: &'static Foo<for<'a> fn(&'a ())>) -> &'static Foo<fn(&'static ())> {`
- `line 29: fn main() {`
Compiler feature gates used: `generic_const_exprs`
Const-generic constructs worth tracking:
- array lengths: `[u8; <T as SadBee>::ASSOC]`; `[(); <T as SadBee>::ASSOC]`
- where bounds: `where [()`
- associated constants: `::P`; `<T as SadBee>::ASSOC`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 15: ^ WARN conflicting implementations of trait`
- `line 16: | WARN the behavior may change in a future release`
- `line 26: ^ ERROR mismatched types`

## Dependencies
Source-level dependencies and harness links:
- `use std::marker::PhantomData`
The test references standard/core library items, usually for marker traits, intrinsics, pointer/reference forms, or compile-time size/alignment expressions.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 32 lines; expected diagnostic markers: 3; explicit directives: 0.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.
