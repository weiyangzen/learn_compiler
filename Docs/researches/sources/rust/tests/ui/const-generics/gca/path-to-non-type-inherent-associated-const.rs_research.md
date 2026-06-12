# Research: sources/rust/tests/ui/const-generics/gca/path-to-non-type-inherent-associated-const.rs

## Purpose
This Rust UI test exercises generic const argument equality and ambiguity handling. The file is scoped to `sources/rust/tests/ui/const-generics/gca` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
Harness directives visible in the source: //@ compile-flags: -Znext-solver

## Important APIs/Data Structures
Primary declarations and items:
- `line 10: struct StructImpl;`
- `line 11: struct GenericStructImpl<const A: usize>;`
- `line 13: impl StructImpl {`
- `line 14: const INHERENT: usize = 1;`
- `line 17: impl<const A: usize> GenericStructImpl<A> {`
- `line 18: const INHERENT: usize = A;`
- `line 21: struct Struct<const N: usize>;`
- `line 23: fn main() {`
Compiler feature gates used: `generic_const_args`, `inherent_associated_types`, `min_generic_const_args`
Const-generic constructs worth tracking:
- const generic arguments: `<const A: usize>`; `<const N: usize>`; `::<{ StructImpl::INHERENT }>`; `::<{ GenericStructImpl::<2>`
- associated constants: `::INHERENT`; `<{ GenericStructImpl::<2>::INHERENT`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 25: ^ ERROR use of `const` in the type system not defined as `type const``
- `line 27: ^ ERROR use of `const` in the type system not defined as `type const``

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.
- const argument equality and typed const syntax can regress through parser, HIR lowering, or trait-solver changes.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 28 lines; expected diagnostic markers: 2; explicit directives: 1.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.
