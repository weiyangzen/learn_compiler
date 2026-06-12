# Research: sources/rust/tests/ui/const-generics/min_const_generics/self-ty-in-const-1.rs

## Purpose
This Rust UI test exercises min const generics restrictions and diagnostics. The file is scoped to `sources/rust/tests/ui/const-generics/min_const_generics` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
No explicit `//@` harness directive appears in the source; the test is driven by the source shape and any companion UI expectation files.

## Important APIs/Data Structures
Primary declarations and items:
- `line 1: trait Foo {`
- `line 2: fn t1() -> [u8; std::mem::size_of::<Self>()]; //~ERROR generic parameters`
- `line 5: struct Bar<T>(T);`
- `line 7: impl Bar<u8> {`
- `line 8: fn t2() -> [u8; std::mem::size_of::<Self>()] { todo!() } // ok`
- `line 11: impl<T> Bar<T> {`
- `line 12: fn t3() -> [u8; std::mem::size_of::<Self>()] {} //~ERROR generic `Self``
- `line 15: trait Baz {`
- `line 16: fn hey();`
- `line 19: impl Baz for u16 {`
- `line 20: fn hey() {`
- `line 25: fn main() {}`
Const-generic constructs worth tracking:
- array lengths: `[u8; std::mem::size_of::<Self>()]`
- const generic arguments: `::<Self>`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 2: ERROR generic parameters`
- `line 12: ERROR generic `Self``

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.
The test references standard/core library items, usually for marker traits, intrinsics, pointer/reference forms, or compile-time size/alignment expressions.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 25 lines; expected diagnostic markers: 2; explicit directives: 0.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.
