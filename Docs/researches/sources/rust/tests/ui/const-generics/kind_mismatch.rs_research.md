# Research: sources/rust/tests/ui/const-generics/kind_mismatch.rs

## Purpose
This Rust UI test exercises const generics UI coverage. The file is scoped to `sources/rust/tests/ui/const-generics` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
No explicit `//@` harness directive appears in the source; the test is driven by the source shape and any companion UI expectation files.

## Important APIs/Data Structures
Primary declarations and items:
- `line 5: pub struct KeyHolder<const K: u8> {}`
- `line 7: pub trait ContainsKey<const K: u8> {}`
- `line 9: pub trait SubsetExcept<P> {}`
- `line 11: impl<K> ContainsKey<K> for KeyHolder<K> {}`
- `line 15: impl<P, T: ContainsKey<0>> SubsetExcept<P> for T {}`
- `line 17: pub fn remove_key<K, S: SubsetExcept<K>>() -> S {`
- `line 21: fn main() {`
Const-generic constructs worth tracking:
- const generic arguments: `<const K: u8>`; `::<_, _>`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 12: ^ ERROR: type provided when a constant was expected`
- `line 13: | ERROR: type provided when a constant was expected`

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 23 lines; expected diagnostic markers: 2; explicit directives: 0.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.
