# Research: sources/rust/tests/ui/const-generics/generic_const_exprs/function-call.rs

## Purpose
This Rust UI test exercises generic const expression well-formedness and evaluation. The file is scoped to `sources/rust/tests/ui/const-generics/generic_const_exprs` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: check-pass test; it is expected to type-check without codegen.
Harness directives visible in the source: //@ check-pass; //@ compile-flags: -Zdeduplicate-diagnostics=yes

## Important APIs/Data Structures
Primary declarations and items:
- `line 4: const fn foo<T>() -> usize {`
- `line 14: fn test<T>() {`
- `line 20: fn main() {}`
Const-generic constructs worth tracking:
- array lengths: `[0; foo::<T>()]`
- const generic arguments: `::<*mut T>`; `< 8` here, // which would cause this function to fail on 32 bit systems. if false { std::mem::size_of::<T>`; `::<T>`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 16: ^ WARN cannot use constants which depend on generic parameters in types`
- `line 17: | WARN this was previously accepted by the compiler but is being phased out`

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.
The test references standard/core library items, usually for marker traits, intrinsics, pointer/reference forms, or compile-time size/alignment expressions.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.
- generic const expression normalization is sensitive to param-env and solver changes.

## Test/Build Signals
- Harness expectation: check-pass test; it is expected to type-check without codegen.
- Source size: 20 lines; expected diagnostic markers: 2; explicit directives: 2.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.
