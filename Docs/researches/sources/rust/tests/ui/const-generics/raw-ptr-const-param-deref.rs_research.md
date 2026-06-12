# Research: sources/rust/tests/ui/const-generics/raw-ptr-const-param-deref.rs

## Purpose
This Rust UI test exercises const generics UI coverage. The file is scoped to `sources/rust/tests/ui/const-generics` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
Harness directives visible in the source: //@ revisions: min adt_const_params full

## Important APIs/Data Structures
Primary declarations and items:
- `line 9: const A: u32 = 3;`
- `line 11: struct Const<const P: *const u32>; //~ ERROR: using raw pointers as const generic parameters`
- `line 13: impl<const P: *const u32> Const<P> {`
- `line 15: fn get() -> u32 {`
- `line 20: fn main() {`
Compiler feature gates used: `adt_const_params`, `unsized_const_params`
Const-generic constructs worth tracking:
- generic const expressions: `{ &A as *const _ }`
- const generic arguments: `<const P: *const u32>`; `::<{ &A as *const _ }>`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Runtime checks or assertions appear in the source, so run-pass behavior also validates the computed values after monomorphization.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 11: ERROR: using raw pointers as const generic parameters`
- `line 14: ^ ERROR: using raw pointers as const generic parameters`

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
Revision directives mean the same source is compiled in multiple configurations, so diagnostics and behavior may be revision-specific.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 22 lines; expected diagnostic markers: 2; explicit directives: 1.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.
