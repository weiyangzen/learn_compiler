# Research: sources/rust/tests/ui/const-generics/mgca/printing_valtrees_supports_non_values.rs

## Purpose
This Rust UI test exercises more generic const arguments and typed const argument syntax. The file is scoped to `sources/rust/tests/ui/const-generics/mgca` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
Harness directives visible in the source: //@ edition: 2024

## Important APIs/Data Structures
Primary declarations and items:
- `line 8: struct Foo;`
- `line 10: trait Trait {`
- `line 12: type const ASSOC: u32;`
- `line 15: fn foo<const N: Foo>() {}`
- `line 17: fn bar<T, const N: u32>() {`
- `line 22: fn baz<T: Trait>() {`
- `line 27: fn main() {}`
- `line 29: fn test_ice_missing_bound<T>() {`
- `line 35: fn test_underscore_inference() {`
Compiler feature gates used: `adt_const_params`, `min_generic_const_args`
Const-generic constructs worth tracking:
- generic const expressions: `{ 0: <T as Trait>::ASSOC }`
- const generic arguments: `<const N: Foo>`; `<T, const N: u32>`; `::<{ Option::Some::<u32>`; `::<u32>`
- associated constants: `::C`; `::S`; `<u32>::S`; `<T as Trait>::ASSOC`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 19: ^ ERROR the constant `Option::<u32>::Some(N)` is not of type `Foo``
- `line 24: ^ ERROR the constant `Option::<u32>::Some(<T as Trait>::ASSOC)` is not of type `Foo``
- `line 31: ^ ERROR the trait bound `T: Trait` is not satisfied`
- `line 32: | ERROR the constant `Option::<u32>::Some(_)` is not of type `Foo``
- `line 37: ^ ERROR the constant `Option::<u32>::Some(_)` is not of type `Foo``

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.
The test references standard/core library items, usually for marker traits, intrinsics, pointer/reference forms, or compile-time size/alignment expressions.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.
- const argument equality and typed const syntax can regress through parser, HIR lowering, or trait-solver changes.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 38 lines; expected diagnostic markers: 5; explicit directives: 1.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.
