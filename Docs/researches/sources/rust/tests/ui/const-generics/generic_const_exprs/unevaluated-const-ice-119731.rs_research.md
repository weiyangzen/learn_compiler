# Research: sources/rust/tests/ui/const-generics/generic_const_exprs/unevaluated-const-ice-119731.rs

## Purpose
This Rust UI test exercises generic const expression well-formedness and evaluation with regression/ICE prevention focus. The file is scoped to `sources/rust/tests/ui/const-generics/generic_const_exprs` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
No explicit `//@` harness directive appears in the source; the test is driven by the source shape and any companion UI expectation files.

## Important APIs/Data Structures
Primary declarations and items:
- `line 7: mod v20 {`
- `line 8: const v4: usize = 512;`
- `line 9: pub type v11 = [[usize; v4]; v4];`
- `line 11: const v2: v11 = [[256; v4]; v4];`
- `line 13: const v0: [[usize; v4]; v4] = v6(v8);`
- `line 16: pub struct v17<const v10: usize, const v7: v11> {`
- `line 22: impl v17<512, v0> {`
- `line 23: pub const fn v21() -> v18 {}`
- `line 28: impl<const v10: usize> v17<v10, v2> {`
- `line 32: pub const fn v21() -> v18 {`
- `line 41: fn main() {}`
Compiler feature gates used: `generic_const_exprs`
Const-generic constructs worth tracking:
- array lengths: `[[usize; v4]`; `[[256; v4]`
- const generic arguments: `<const v10: usize, const v7: v11>`; `<const v10: usize>`; `::<v10, v2>`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 10: ^ WARN type `v11` should have an upper camel case name`
- `line 14: ^ ERROR cannot find value `v8` in this scope`
- `line 15: | ERROR cannot find function `v6` in this scope`
- `line 17: ^ WARN type `v17` should have an upper camel case name`
- `line 18: | ERROR `[[usize; v4]; v4]` is forbidden as the type of a const generic parameter`
- `line 24: ^ ERROR cannot find type `v18` in this scope`
- `line 25: | ERROR duplicate definitions with name `v21``
- `line 29: ^ ERROR: maximum number of nodes exceeded in constant v20::v17::<v10, v2>::{constant#0}`
- Additional expected diagnostics are present (5 more).

## Dependencies
Source-level dependencies and harness links:
- `pub use v20::{v13, v17}`

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.
- generic const expression normalization is sensitive to param-env and solver changes.
- the file captures a narrow historical regression and may fail by reintroducing an ICE rather than a normal diagnostic.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 41 lines; expected diagnostic markers: 13; explicit directives: 0.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.
