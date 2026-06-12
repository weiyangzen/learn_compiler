# Research: sources/rust/tests/ui/const-generics/mgca/tuple_expr_type_mismatch.rs

## Purpose
This Rust UI test exercises more generic const arguments and typed const argument syntax. The file is scoped to `sources/rust/tests/ui/const-generics/mgca` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
No explicit `//@` harness directive appears in the source; the test is driven by the source shape and any companion UI expectation files.

## Important APIs/Data Structures
Primary declarations and items:
- `line 8: fn foo<const X: (bool, i32)>() {}`
- `line 9: fn bar<const Y: ([u8; 2], i32)>() {}`
- `line 10: fn qux<const Z: (char, i32)>() {}`
- `line 12: fn main() {`
Const-generic constructs worth tracking:
- array lengths: `[u8; 2]`
- const generic arguments: `<const X: (bool, i32)>`; `<const Y: ([u8; 2], i32)>`; `<const Z: (char, i32)>`; `::<{ (1, true) }>`; `::<{ (1_u32, [1, 2]) }>`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 14: ^ ERROR: type annotations needed for the literal`
- `line 16: ^ ERROR: expected `i32`, found const array`
- `line 18: ^ ERROR: the constant `1` is not of type `char``
- `line 19: | ERROR: the constant `'a'` is not of type `i32`

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.
- const argument equality and typed const syntax can regress through parser, HIR lowering, or trait-solver changes.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 20 lines; expected diagnostic markers: 4; explicit directives: 0.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.
