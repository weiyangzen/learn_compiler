# Research: sources/rust/tests/ui/const-generics/parser-error-recovery/issue-89013-no-kw.rs

## Purpose
This Rust UI test exercises parser recovery for malformed const generic syntax with regression/ICE prevention focus. The file is scoped to `sources/rust/tests/ui/const-generics/parser-error-recovery` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
No explicit `//@` harness directive appears in the source; the test is driven by the source shape and any companion UI expectation files.

## Important APIs/Data Structures
Primary declarations and items:
- `line 1: trait Foo<const N: usize> {`
- `line 2: fn do_x(&self) -> [u8; N];`
- `line 5: struct Bar;`
- `line 7: const T: usize = 42;`
- `line 9: impl Foo<N = 3> for Bar {`
- `line 12: fn do_x(&self) -> [u8; 3] {`
- `line 17: fn main() {}`
Const-generic constructs worth tracking:
- array lengths: `[u8; N]`; `[u8; 3]`; `[0u8; 3]`
- const generic arguments: `<const N: usize>`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 10: ^ ERROR associated item constraints are not allowed here`
- `line 11: | ERROR associated const equality is incomplete`

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.
- the file captures a narrow historical regression and may fail by reintroducing an ICE rather than a normal diagnostic.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 17 lines; expected diagnostic markers: 2; explicit directives: 0.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.
