# Research: sources/rust/tests/ui/const-generics/generic_const_exprs/non-local-const.rs

## Purpose
This Rust UI test exercises generic const expression well-formedness and evaluation. The file is scoped to `sources/rust/tests/ui/const-generics/generic_const_exprs` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
Harness directives visible in the source: //@ aux-build:non_local_type_const.rs

## Important APIs/Data Structures
Primary declarations and items:
- `line 10: pub trait Foo {}`
- `line 11: impl Foo for [u8; non_local_type_const::NON_LOCAL_CONST] {}`
Compiler feature gates used: `generic_const_exprs`, `min_generic_const_args`
Const-generic constructs worth tracking:
- array lengths: `[u8; non_local_type_const::NON_LOCAL_CONST]`
- associated constants: `::NON_LOCAL_CONST`

## Control Flow
There is no meaningful runtime control flow beyond item definition and type checking. The harness mainly exercises parsing, lowering, trait solving, const-evaluatability, and diagnostics during compilation.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 12: ^ ERROR the constant `'a'` is not of type `usize``

## Dependencies
Source-level dependencies and harness links:
- `extern crate non_local_type_const`
- `//@ aux-build:non_local_type_const.rs`

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
Auxiliary crate directives make this file part of a cross-crate scenario; changes must keep the auxiliary source and consuming test aligned.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.
- generic const expression normalization is sensitive to param-env and solver changes.
- cross-crate metadata serialization can hide failures until the dependent test is built.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 12 lines; expected diagnostic markers: 1; explicit directives: 1.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Build ordering depends on `aux-build` directives, so the auxiliary crate must be compiled before the consumer test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.
