# Research: sources/rust/tests/ui/const-generics/invalid-rustc_legacy_const_generics-arguments.rs

## Purpose
This Rust UI test exercises const generics UI coverage. The file is scoped to `sources/rust/tests/ui/const-generics` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
No explicit `//@` harness directive appears in the source; the test is driven by the source shape and any companion UI expectation files.

## Important APIs/Data Structures
Primary declarations and items:
- `line 4: fn foo1() {}`
- `line 7: fn foo2<const X: usize>() {}`
- `line 10: fn foo3<const X: usize>(_: u8) {}`
- `line 13: fn foo4<const X: usize>() {}`
- `line 18: fn foo5<const X: usize, const Y: usize, const Z: usize, const W: usize>() {}`
- `line 21: struct S;`
- `line 26: fn foo6<const X: usize>() {}`
- `line 30: fn foo7<const X: usize>(); //~ ERROR foreign items may not have const parameters`
- `line 34: fn foo8<X>() {}`
- `line 36: impl S {`
- `line 38: fn foo9<const X: usize>() {}`
- `line 42: fn bar1() {}`
- Additional declarations are present (2 more), but the key surface is summarized above.
Compiler feature gates used: `rustc_attrs`
Const-generic constructs worth tracking:
- const generic arguments: `<const X: usize>`; `<const X: usize, const Y: usize, const Z: usize, const W: usize>`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 3: ERROR #[rustc_legacy_const_generics] must have one index for`
- `line 6: ERROR index exceeds number of arguments`
- `line 9: ERROR index exceeds number of arguments`
- `line 12: ERROR malformed `rustc_legacy_const_generics` attribute input`
- `line 16: ^ ERROR malformed `rustc_legacy_const_generics` attribute input`
- `line 17: ^^ ERROR malformed `rustc_legacy_const_generics` attribute input`
- `line 20: ERROR `#[rustc_legacy_const_generics]` attribute cannot be used on structs`
- `line 24: ^ ERROR suffixed literals are not allowed in attributes`
- Additional expected diagnostics are present (7 more).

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
- Source size: 47 lines; expected diagnostic markers: 15; explicit directives: 0.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.
