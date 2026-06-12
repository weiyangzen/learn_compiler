# Research: sources/rust/tests/ui/const-generics/slice-const-param.rs

## Purpose
This Rust UI test exercises const generics UI coverage with regression/ICE prevention focus. The file is scoped to `sources/rust/tests/ui/const-generics` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: run-pass test; it is expected to compile and execute successfully.
Harness directives visible in the source: //@ run-pass

## Important APIs/Data Structures
Primary declarations and items:
- `line 6: pub fn function_with_str<const STRING: &'static str>() -> &'static str {`
- `line 10: pub fn function_with_bytes<const BYTES: &'static [u8]>() -> &'static [u8] {`
- `line 16: struct MyStr(str);`
- `line 18: fn function_with_my_str<const S: &'static MyStr>() -> &'static MyStr {`
- `line 22: impl MyStr {`
- `line 23: const fn new(s: &'static str) -> &'static MyStr {`
- `line 27: fn as_str(&self) -> &str {`
- `line 32: pub fn main() {`
Compiler feature gates used: `adt_const_params`, `unsized_const_params`
Const-generic constructs worth tracking:
- const generic arguments: `<const STRING: &'static str>`; `<const BYTES: &'static [u8]>`; `<const S: &'static MyStr>`; `::<"Rust">`; `::<"ℇ㇈↦">`
- associated constants: `::C`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Runtime checks or assertions appear in the source, so run-pass behavior also validates the computed values after monomorphization.

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.
The test references standard/core library items, usually for marker traits, intrinsics, pointer/reference forms, or compile-time size/alignment expressions.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.
- the file captures a narrow historical regression and may fail by reintroducing an ICE rather than a normal diagnostic.

## Test/Build Signals
- Harness expectation: run-pass test; it is expected to compile and execute successfully.
- Source size: 39 lines; expected diagnostic markers: 0; explicit directives: 1.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- The primary signal is successful checking/building/running under the UI harness configuration.
