# Research: sources/rust/tests/ui/const-generics/mgca/explicit_anon_consts_literals_hack.rs

## Purpose
This Rust UI test exercises more generic const arguments and typed const argument syntax. The file is scoped to `sources/rust/tests/ui/const-generics/mgca` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: check-pass test; it is expected to type-check without codegen.
Harness directives visible in the source: //@ check-pass

## Important APIs/Data Structures
Primary declarations and items:
- `line 6: trait Trait {`
- `line 7: type const ASSOC: isize;`
- `line 10: fn ace<T: Trait<ASSOC = 1, ASSOC = -1>>() {}`
- `line 11: fn repeat_count() {`
- `line 14: type ArrLen = [(); 1];`
- `line 15: struct Foo<const N: isize>;`
- `line 16: type NormalArg = (Foo<1>, Foo<-1>);`
- `line 19: struct ADT { field: u8 }`
- `line 21: fn struct_expr() {`
- `line 22: fn takes_n<const N: ADT>() {}`
- `line 29: fn main() {}`
Compiler feature gates used: `adt_const_params`, `min_generic_const_args`
Const-generic constructs worth tracking:
- array lengths: `[(); 1]`
- const generic arguments: `<const N: isize>`; `<const N: ADT>`; `::<{ ADT { field: 1 } }>`; `::<{ ADT { field: const { 1 } } }>`
- associated constants: `::C`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.
The test references standard/core library items, usually for marker traits, intrinsics, pointer/reference forms, or compile-time size/alignment expressions.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.
- const argument equality and typed const syntax can regress through parser, HIR lowering, or trait-solver changes.

## Test/Build Signals
- Harness expectation: check-pass test; it is expected to type-check without codegen.
- Source size: 29 lines; expected diagnostic markers: 0; explicit directives: 1.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- The primary signal is successful checking/building/running under the UI harness configuration.
