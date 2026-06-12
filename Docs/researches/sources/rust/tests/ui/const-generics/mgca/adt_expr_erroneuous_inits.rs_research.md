# Research: sources/rust/tests/ui/const-generics/mgca/adt_expr_erroneuous_inits.rs

## Purpose
This Rust UI test exercises more generic const arguments and typed const argument syntax. The file is scoped to `sources/rust/tests/ui/const-generics/mgca` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
No explicit `//@` harness directive appears in the source; the test is driven by the source shape and any companion UI expectation files.

## Important APIs/Data Structures
Primary declarations and items:
- `line 9: struct Foo<T> { field: T }`
- `line 11: fn NonStruct() {}`
- `line 13: fn accepts<const N: Foo<u8>>() {}`
- `line 15: fn bar() {`
Compiler feature gates used: `adt_const_params`, `min_generic_const_args`
Const-generic constructs worth tracking:
- const generic arguments: `<const N: Foo<u8>`; `::<{ Foo::<u8>`; `::<{ Fooo::<u8>`; `::<{ NonStruct { }}>`
- associated constants: `::S`; `::C`

## Control Flow
There is no meaningful runtime control flow beyond item definition and type checking. The harness mainly exercises parsing, lowering, trait solving, const-evaluatability, and diagnostics during compilation.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 17: ^ ERROR: struct expression with missing field initialiser for `field``
- `line 19: ^ ERROR: struct expression with multiple initialisers for `field``
- `line 21: ^ ERROR: cannot find struct, variant or union type `Fooo` in this scope`
- `line 22: | ERROR: struct expression with invalid base path`
- `line 24: ^ ERROR: expected struct, variant or union type, found function `NonStruct``
- `line 25: | ERROR: struct expression with invalid base path`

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
- Source size: 26 lines; expected diagnostic markers: 6; explicit directives: 0.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.
