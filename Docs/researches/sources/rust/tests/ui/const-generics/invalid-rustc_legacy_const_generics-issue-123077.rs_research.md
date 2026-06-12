# Research: sources/rust/tests/ui/const-generics/invalid-rustc_legacy_const_generics-issue-123077.rs

## Purpose
This Rust UI test exercises const generics UI coverage with regression/ICE prevention focus. The file is scoped to `sources/rust/tests/ui/const-generics` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
Harness directives visible in the source: //@ only-x86_64

## Important APIs/Data Structures
Primary declarations and items:
- `line 3: const fn foo<const U: i32>() -> i32 {`
- `line 7: fn main() {`
- `line 24: struct F();`
- `line 33: struct Struct<T> {`
Const-generic constructs worth tracking:
- const generic arguments: `<const U: i32>`; `::<{ 1 + 2 }>`; `::<3>`
- associated constants: `::_`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 9: ^ ERROR invalid argument to a legacy const generic`
- `line 12: ^ ERROR invalid argument to a legacy const generic`
- `line 15: ^ ERROR invalid argument to a legacy const generic`
- `line 18: ^ ERROR invalid argument to a legacy const generic`
- `line 21: ^ ERROR invalid argument to a legacy const generic`
- `line 25: ^ ERROR invalid argument to a legacy const generic`
- `line 30: ^ ERROR invalid argument to a legacy const generic`
- `line 37: ^ ERROR invalid argument to a legacy const generic`

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.
The test references standard/core library items, usually for marker traits, intrinsics, pointer/reference forms, or compile-time size/alignment expressions.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.
- the file captures a narrow historical regression and may fail by reintroducing an ICE rather than a normal diagnostic.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 38 lines; expected diagnostic markers: 8; explicit directives: 1.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.
