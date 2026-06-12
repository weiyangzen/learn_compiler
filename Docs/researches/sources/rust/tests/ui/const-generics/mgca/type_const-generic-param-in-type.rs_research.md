# Research: sources/rust/tests/ui/const-generics/mgca/type_const-generic-param-in-type.rs

## Purpose
This Rust UI test exercises more generic const arguments and typed const argument syntax. The file is scoped to `sources/rust/tests/ui/const-generics/mgca` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: UI test source; expected result is inferred by the Rust UI harness and adjacent stderr metadata.
Harness directives visible in the source: //@ revisions: nogate gate; //@ [gate] check-fail

## Important APIs/Data Structures
Primary declarations and items:
- `line 8: type const FOO<T: core::marker::ConstParamTy_>: [T; 0] = const { [] };`
- `line 12: type const BAR<const N: usize>: [(); N] = const { [] };`
- `line 16: type const BAZ<'a>: [&'a (); 0] = const { [] };`
- `line 20: trait Tr {`
- `line 21: type const ASSOC<T: core::marker::ConstParamTy_>: [T; 0];`
- `line 24: type const ASSOC_CONST<const N: usize>: [(); N];`
- `line 27: type const ASSOC_LT<'a>: [&'a (); 0];`
- `line 31: impl Tr for () {`
- `line 32: type const ASSOC<T: core::marker::ConstParamTy_>: [T; 0] = const { [] };`
- `line 36: type const ASSOC_CONST<const N: usize>: [(); N] = const { [] };`
- `line 40: type const ASSOC_LT<'a>: [&'a (); 0] = const { [] };`
- `line 45: fn main() {}`
Compiler feature gates used: `adt_const_params`, `generic_const_items`, `generic_const_parameter_types`, `min_generic_const_args`, `unsized_const_params`
Const-generic constructs worth tracking:
- array lengths: `[T; 0]`; `[(); N]`; `[&'a (); 0]`
- const generic arguments: `<T: core::marker::ConstParamTy_>`; `<const N: usize>`
- associated constants: `::C`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.
The test references standard/core library items, usually for marker traits, intrinsics, pointer/reference forms, or compile-time size/alignment expressions.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
Revision directives mean the same source is compiled in multiple configurations, so diagnostics and behavior may be revision-specific.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.
- const argument equality and typed const syntax can regress through parser, HIR lowering, or trait-solver changes.

## Test/Build Signals
- Harness expectation: UI test source; expected result is inferred by the Rust UI harness and adjacent stderr metadata.
- Source size: 45 lines; expected diagnostic markers: 0; explicit directives: 2.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- The primary signal is successful checking/building/running under the UI harness configuration.
