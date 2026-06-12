# Research: sources/rust/tests/ui/const-generics/mgca/unbraced_const_block_const_arg_gated.rs

## Purpose
This Rust UI test exercises more generic const arguments and typed const argument syntax. The file is scoped to `sources/rust/tests/ui/const-generics/mgca` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
No explicit `//@` harness directive appears in the source; the test is driven by the source shape and any companion UI expectation files.

## Important APIs/Data Structures
Primary declarations and items:
- `line 4: struct Inner<const N: usize>;`
- `line 6: struct Foo<`
- `line 7: const PARAM_TY: Inner<const { 1 }>,`
- `line 9: const DEFAULT: usize = const { 1 },`
- `line 13: type Array = [(); const { 1 }];`
- `line 14: type NormalTy = Inner<const { 1 }>;`
- `line 17: fn repeat() {`
- `line 21: fn body_ty() {`
- `line 26: fn generic<const N: usize>() {`
- `line 33: const NON_TYPE_CONST: usize = const { 1 };`
- `line 36: type const TYPE_CONST: usize = const { 1 };`
- `line 40: static STATIC: usize = const { 1 };`
- Additional declarations are present (1 more), but the key surface is summarized above.
Compiler feature gates used: `adt_const_params`
Const-generic constructs worth tracking:
- array lengths: `[(); const { 1 }]`; `[1_u8; const { 1 }]`
- const generic arguments: `<const N: usize>`; `< const PARAM_TY: Inner<const { 1 }>`; `<const { 1 }>`; `::<const { 1 }>`
- associated constants: `::C`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 8: ^ ERROR: unbraced const blocks as const args are experimental`
- `line 10: ^ ERROR: unbraced const blocks as const args are experimental`
- `line 15: ^ ERROR: unbraced const blocks as const args are experimental`
- `line 23: ^ ERROR: unbraced const blocks as const args are experimental`
- `line 29: ^ ERROR: unbraced const blocks as const args are experimental`
- `line 37: ^ ERROR: `type const` syntax is experimental [E0658]`
- `line 38: | ERROR: top-level `type const` are unstable [E0658]`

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
- Source size: 42 lines; expected diagnostic markers: 7; explicit directives: 0.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.
