# Research: sources/rust/tests/ui/const-generics/slice-const-param-mismatch.rs

## Purpose
This Rust UI test exercises const generics UI coverage with regression/ICE prevention focus. The file is scoped to `sources/rust/tests/ui/const-generics` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
Harness directives visible in the source: //@ revisions: min adt_const_params full

## Important APIs/Data Structures
Primary declarations and items:
- `line 8: struct ConstString<const T: &'static str>;`
- `line 11: struct ConstBytes<const T: &'static [u8]>;`
- `line 15: pub fn main() {`
Compiler feature gates used: `adt_const_params`, `unsized_const_params`
Const-generic constructs worth tracking:
- const generic arguments: `<const T: &'static str>`; `<const T: &'static [u8]>`; `::<"Hello">`; `::<"World">`; `::<"ℇ㇈↦">`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 17: ERROR mismatched types`
- `line 19: ERROR mismatched types`
- `line 21: ERROR mismatched types`

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
Revision directives mean the same source is compiled in multiple configurations, so diagnostics and behavior may be revision-specific.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.
- the file captures a narrow historical regression and may fail by reintroducing an ICE rather than a normal diagnostic.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 22 lines; expected diagnostic markers: 3; explicit directives: 1.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.
