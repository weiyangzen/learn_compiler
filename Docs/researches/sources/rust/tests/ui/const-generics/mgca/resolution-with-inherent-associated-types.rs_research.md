# Research: sources/rust/tests/ui/const-generics/mgca/resolution-with-inherent-associated-types.rs

## Purpose
This Rust UI test exercises more generic const arguments and typed const argument syntax. The file is scoped to `sources/rust/tests/ui/const-generics/mgca` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
Harness directives visible in the source: //@compile-flags: --crate-type=lib

## Important APIs/Data Structures
Primary declarations and items:
- `line 8: trait Trait {}`
- `line 10: struct Struct<const N: usize>;`
- `line 12: type Alias<T: Trait> = Struct<{ Struct::N }>;`
Compiler feature gates used: `inherent_associated_types`, `min_generic_const_args`
Const-generic constructs worth tracking:
- const generic arguments: `<const N: usize>`; `<{ Struct::N }>`
- associated constants: `::N`

## Control Flow
There is no meaningful runtime control flow beyond item definition and type checking. The harness mainly exercises parsing, lowering, trait solving, const-evaluatability, and diagnostics during compilation.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 13: ^ ERROR: missing generics for struct `Struct` [E0107]`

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
- Source size: 13 lines; expected diagnostic markers: 1; explicit directives: 1.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.
