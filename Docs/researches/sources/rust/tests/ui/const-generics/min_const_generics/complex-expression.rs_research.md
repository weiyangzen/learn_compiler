# Research: sources/rust/tests/ui/const-generics/min_const_generics/complex-expression.rs

## Purpose
This Rust UI test exercises min const generics restrictions and diagnostics. The file is scoped to `sources/rust/tests/ui/const-generics/min_const_generics` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
Harness directives visible in the source: //@ compile-flags: -Zdeduplicate-diagnostics=yes

## Important APIs/Data Structures
Primary declarations and items:
- `line 4: fn test<const N: usize>() {}`
- `line 6: fn ok<const M: usize>() -> [u8; M] {`
- `line 10: struct Break0<const N: usize>([u8; { N + 1 }]);`
- `line 13: struct Break1<const N: usize>([u8; { { N } }]);`
- `line 16: fn break2<const N: usize>() {`
- `line 21: fn break3<const N: usize>() {`
- `line 26: struct BreakTy0<T>(T, [u8; { size_of::<*mut T>() }]);`
- `line 29: struct BreakTy1<T>(T, [u8; { { size_of::<*mut T>() } }]);`
- `line 32: fn break_ty2<T>() {`
- `line 37: fn break_ty3<T>() {`
- `line 44: trait Foo {`
- `line 45: const ASSOC: usize;`
- Additional declarations are present (1 more), but the key surface is summarized above.
Const-generic constructs worth tracking:
- generic const expressions: `{ N + 1 }`
- array lengths: `[u8; M]`; `[0; { M }]`; `[u8; { N + 1 }]`; `[u8; { { N } }]`; `[u8; N + 1]`
- const generic arguments: `<const N: usize>`; `<const M: usize>`; `::<*mut T>`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 11: ^ ERROR generic parameters may not be used in const operations`
- `line 14: ^ ERROR generic parameters may not be used in const operations`
- `line 18: ^ ERROR generic parameters may not be used in const operations`
- `line 23: ^ ERROR generic parameters may not be used in const operations`
- `line 27: ^ ERROR generic parameters may not be used in const operations`
- `line 30: ^ ERROR generic parameters may not be used in const operations`
- `line 34: ^ ERROR generic parameters may not be used in const operations`
- `line 39: ^ WARN cannot use constants which depend on generic parameters in types`
- Additional expected diagnostics are present (1 more).

## Dependencies
Source-level dependencies and harness links:
- `use std::mem::size_of`
The test references standard/core library items, usually for marker traits, intrinsics, pointer/reference forms, or compile-time size/alignment expressions.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 48 lines; expected diagnostic markers: 9; explicit directives: 1.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.
