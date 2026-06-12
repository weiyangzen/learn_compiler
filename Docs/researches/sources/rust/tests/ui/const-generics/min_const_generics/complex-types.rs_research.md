# Research: sources/rust/tests/ui/const-generics/min_const_generics/complex-types.rs

## Purpose
This Rust UI test exercises min const generics restrictions and diagnostics. The file is scoped to `sources/rust/tests/ui/const-generics/min_const_generics` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
No explicit `//@` harness directive appears in the source; the test is driven by the source shape and any companion UI expectation files.

## Important APIs/Data Structures
Primary declarations and items:
- `line 3: struct Foo<const N: [u8; 0]>;`
- `line 6: struct Bar<const N: ()>;`
- `line 9: struct No;`
- `line 11: struct Fez<const N: No>;`
- `line 14: struct Faz<const N: &'static u8>;`
- `line 17: struct Fiz<const N: !>;`
- `line 20: enum Goo<const N: ()> { A, B }`
- `line 23: union Boo<const N: ()> { a: () }`
- `line 27: fn main() {}`
Compiler feature gates used: `never_type`
Const-generic constructs worth tracking:
- array lengths: `[u8; 0]`
- const generic arguments: `<const N: [u8; 0]>`; `<const N: ()>`; `<const N: No>`; `<const N: &'static u8>`; `<const N: !>`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 4: ^ ERROR `[u8; 0]` is forbidden`
- `line 7: ^ ERROR `()` is forbidden`
- `line 12: ^ ERROR `No` is forbidden`
- `line 15: ^ ERROR `&'static u8` is forbidden`
- `line 18: ^ ERROR `!` is forbidden`
- `line 21: ^ ERROR `()` is forbidden`
- `line 24: ^ ERROR `()` is forbidden`

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 27 lines; expected diagnostic markers: 7; explicit directives: 0.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.
