# Research: sources/rust/tests/ui/const-generics/mgca/multi_braced_direct_const_args.rs

## Purpose
This Rust UI test exercises more generic const arguments and typed const argument syntax. The file is scoped to `sources/rust/tests/ui/const-generics/mgca` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: check-pass test; it is expected to type-check without codegen.
Harness directives visible in the source: //@ check-pass

## Important APIs/Data Structures
Primary declarations and items:
- `line 6: struct Foo<const N: usize>;`
- `line 8: trait Trait {`
- `line 9: type const ASSOC: usize;`
- `line 12: type Arr<const N: usize> = [(); {{{ N }}}];`
- `line 13: type Arr2<T> = [(); {{{ <T as Trait>::ASSOC }}}];`
- `line 14: type Ty<const N: usize> = Foo<{{{ N }}}>;`
- `line 15: type Ty2<T> = Foo<{{{ <T as Trait>::ASSOC }}}>;`
- `line 16: struct Default<const N: usize, const M: usize = {{{ N }}}>;`
- `line 17: struct Default2<T: Trait, const M: usize = {{{ <T as Trait>::ASSOC }}}>(T);`
- `line 19: fn repeat<T: Trait, const N: usize>() {`
- `line 24: fn main() {}`
Compiler feature gates used: `min_generic_const_args`
Const-generic constructs worth tracking:
- generic const expressions: `{ <T as Trait>::ASSOC }`
- array lengths: `[(); {{{ N }}}]`; `[(); {{{ <T as Trait>::ASSOC }}}]`
- const generic arguments: `<const N: usize>`; `<{{{ N }}}>`; `<{{{ <T as Trait>`; `<const N: usize, const M: usize = {{{ N }}}>`; `<T: Trait, const M: usize = {{{ <T as Trait>`
- associated constants: `<T as Trait>::ASSOC`; `<{{{ <T as Trait>::ASSOC`; `<T: Trait, const M: usize = {{{ <T as Trait>::ASSOC`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.
- const argument equality and typed const syntax can regress through parser, HIR lowering, or trait-solver changes.

## Test/Build Signals
- Harness expectation: check-pass test; it is expected to type-check without codegen.
- Source size: 24 lines; expected diagnostic markers: 0; explicit directives: 1.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- The primary signal is successful checking/building/running under the UI harness configuration.
