# Research: sources/rust/tests/ui/const-generics/min_const_generics/forbid-self-no-normalize.rs

## Purpose
This Rust UI test exercises min const generics restrictions and diagnostics. The file is scoped to `sources/rust/tests/ui/const-generics/min_const_generics` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
No explicit `//@` harness directive appears in the source; the test is driven by the source shape and any companion UI expectation files.

## Important APIs/Data Structures
Primary declarations and items:
- `line 1: trait AlwaysApplicable {`
- `line 2: type Assoc;`
- `line 4: impl<T: ?Sized> AlwaysApplicable for T {`
- `line 5: type Assoc = usize;`
- `line 8: trait BindsParam<T> {`
- `line 9: type ArrayTy;`
- `line 11: impl<T> BindsParam<T> for <T as AlwaysApplicable>::Assoc {`
- `line 12: type ArrayTy = [u8; Self::MAX]; //~ ERROR generic `Self``
- `line 15: fn main() {}`
Const-generic constructs worth tracking:
- array lengths: `[u8; Self::MAX]`
- associated constants: `<T as AlwaysApplicable>::A`; `::MAX`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 12: ERROR generic `Self``

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 15 lines; expected diagnostic markers: 1; explicit directives: 0.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.
