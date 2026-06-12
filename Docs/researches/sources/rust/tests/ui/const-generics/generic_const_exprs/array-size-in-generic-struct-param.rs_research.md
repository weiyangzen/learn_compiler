# Research: sources/rust/tests/ui/const-generics/generic_const_exprs/array-size-in-generic-struct-param.rs

## Purpose
This Rust UI test exercises generic const expression well-formedness and evaluation. The file is scoped to `sources/rust/tests/ui/const-generics/generic_const_exprs` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: UI test source; expected result is inferred by the Rust UI harness and adjacent stderr metadata.
Harness directives visible in the source: //@ revisions: full min

## Important APIs/Data Structures
Primary declarations and items:
- `line 8: struct ArithArrayLen<const N: usize>([u32; 0 + N]);`
- `line 17: struct Config {`
- `line 21: struct B<const CFG: Config> {`
- `line 28: const C: Config = Config { arr_size: 5 };`
- `line 30: fn main() {`
Compiler feature gates used: `adt_const_params`, `generic_const_exprs`
Const-generic constructs worth tracking:
- array lengths: `[u32; 0 + N]`; `[u8; CFG.arr_size]`
- const generic arguments: `<const N: usize>`; `<const CFG: Config>`; `::<C>`
- associated constants: `::C`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Runtime checks or assertions appear in the source, so run-pass behavior also validates the computed values after monomorphization.

## Dependencies
Source-level dependencies and harness links:
- `use std::marker::ConstParamTy`
The test references standard/core library items, usually for marker traits, intrinsics, pointer/reference forms, or compile-time size/alignment expressions.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
Revision directives mean the same source is compiled in multiple configurations, so diagnostics and behavior may be revision-specific.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.
- generic const expression normalization is sensitive to param-env and solver changes.

## Test/Build Signals
- Harness expectation: UI test source; expected result is inferred by the Rust UI harness and adjacent stderr metadata.
- Source size: 33 lines; expected diagnostic markers: 0; explicit directives: 1.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- The primary signal is successful checking/building/running under the UI harness configuration.
