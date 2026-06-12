# Research: sources/rust/tests/ui/const-generics/mgca/explicit_anon_consts.rs

## Purpose
This Rust UI test exercises more generic const arguments and typed const argument syntax. The file is scoped to `sources/rust/tests/ui/const-generics/mgca` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
No explicit `//@` harness directive appears in the source; the test is driven by the source shape and any companion UI expectation files.

## Important APIs/Data Structures
Primary declarations and items:
- `line 7: struct Foo<const N: usize>;`
- `line 9: type Adt1<const N: usize> = Foo<N>;`
- `line 10: type Adt2<const N: usize> = Foo<{ N }>;`
- `line 11: type Adt3<const N: usize> = Foo<const { N }>;`
- `line 13: type Adt4<const N: usize> = Foo<{ 1 + 1 }>;`
- `line 15: type Adt5<const N: usize> = Foo<const { 1 + 1 }>;`
- `line 17: type Arr<const N: usize> = [(); N];`
- `line 18: type Arr2<const N: usize> = [(); { N }];`
- `line 19: type Arr3<const N: usize> = [(); const { N }];`
- `line 21: type Arr4<const N: usize> = [(); 1 + 1];`
- `line 23: type Arr5<const N: usize> = [(); const { 1 + 1 }];`
- `line 25: fn repeats<const N: usize>() -> [(); N] {`
- Additional declarations are present (14 more), but the key surface is summarized above.
Compiler feature gates used: `generic_const_items`, `min_generic_const_args`
Const-generic constructs worth tracking:
- array lengths: `[(); N]`; `[(); { N }]`; `[(); const { N }]`; `[(); 1 + 1]`; `[(); const { 1 + 1 }]`
- const generic arguments: `<const N: usize>`; `<{ N }>`; `<const { N }>`; `<{ 1 + 1 }>`; `<const { 1 + 1 }>`

## Control Flow
There is no meaningful runtime control flow beyond item definition and type checking. The harness mainly exercises parsing, lowering, trait solving, const-evaluatability, and diagnostics during compilation.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 12: ^ ERROR: generic parameters may not be used in const operations`
- `line 14: ^ ERROR: complex const arguments must be placed inside of a `const` block`
- `line 20: ^ ERROR: generic parameters may not be used in const operations`
- `line 22: ^ ERROR: complex const arguments must be placed inside of a `const` block`
- `line 29: ^ ERROR: generic parameters may not be used in const operations`
- `line 31: ^ ERROR: complex const arguments must be placed inside of a `const` block`
- `line 34: ^ ERROR: generic parameters may not be used in const operations`
- `line 43: ^ ERROR: generic parameters may not be used in const operations`
- Additional expected diagnostics are present (5 more).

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
- Source size: 73 lines; expected diagnostic markers: 13; explicit directives: 0.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.
