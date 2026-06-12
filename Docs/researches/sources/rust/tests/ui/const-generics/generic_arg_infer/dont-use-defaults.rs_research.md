# Research: sources/rust/tests/ui/const-generics/generic_arg_infer/dont-use-defaults.rs

## Purpose
This Rust UI test exercises const generic argument inference. The file is scoped to `sources/rust/tests/ui/const-generics/generic_arg_infer` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: run-pass test; it is expected to compile and execute successfully.
Harness directives visible in the source: //@ run-pass

## Important APIs/Data Structures
Primary declarations and items:
- `line 3: struct Foo<const N: usize = 2>;`
- `line 4: impl<const N: usize> Foo<N> {`
- `line 5: fn make_arr() -> [(); N] {`
- `line 10: fn main() {`
Const-generic constructs worth tracking:
- array lengths: `[(); N]`
- const generic arguments: `<const N: usize = 2>`; `<const N: usize>`; `::<_>`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- the main risk is accidental broadening or narrowing of accepted const-generic syntax and diagnostics.

## Test/Build Signals
- Harness expectation: run-pass test; it is expected to compile and execute successfully.
- Source size: 12 lines; expected diagnostic markers: 0; explicit directives: 1.
- The primary signal is successful checking/building/running under the UI harness configuration.
