# Research: sources/rust/tests/ui/const-generics/mgca/tuple_ctor_erroneous.rs

## Purpose
This Rust UI test exercises more generic const arguments and typed const argument syntax. The file is scoped to `sources/rust/tests/ui/const-generics/mgca` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
No explicit `//@` harness directive appears in the source; the test is driven by the source shape and any companion UI expectation files.

## Important APIs/Data Structures
Primary declarations and items:
- `line 7: struct Point(u32, u32);`
- `line 10: enum MyEnum<T> {`
- `line 16: type const CONST_ITEM: u32 = 42;`
- `line 18: fn accepts_point<const P: Point>() {}`
- `line 19: fn accepts_enum<const E: MyEnum<u32>>() {}`
- `line 21: fn non_ctor() {}`
- `line 23: fn test_errors<const N: usize>() {`
- `line 47: fn main() {}`
Compiler feature gates used: `adt_const_params`, `min_generic_const_args`
Const-generic constructs worth tracking:
- const generic arguments: `<const P: Point>`; `<const E: MyEnum<u32>`; `<const N: usize>`; `::<{ Point(N) }>`; `::<{ Point(N, N, N) }>`
- associated constants: `::C`; `::V`; `<u32>::V`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 25: ^ ERROR tuple constructor has 2 arguments but 1 were provided`
- `line 28: ^ ERROR tuple constructor has 2 arguments but 3 were provided`
- `line 31: ^ ERROR cannot find function, tuple struct or tuple variant `UnresolvedIdent` in this scope`
- `line 32: | ERROR tuple constructor with invalid base path`
- `line 35: ^ ERROR complex const arguments must be placed inside of a `const` block`
- `line 38: ^ ERROR tuple constructor with invalid base path`
- `line 41: ^ ERROR the constant `Point` is not of type `Point``
- `line 44: ^ ERROR the constant `MyEnum::<u32>::Variant` is not of type `MyEnum<u32>``

## Dependencies
Source-level dependencies and harness links:
- `use std::marker::ConstParamTy`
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
- Source size: 47 lines; expected diagnostic markers: 8; explicit directives: 0.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.
