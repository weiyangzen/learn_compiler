# Research: sources/rust/tests/ui/const-generics/generic_const_exprs/poly-const-uneval-ice-106423.rs

## Purpose
This Rust UI test exercises generic const expression well-formedness and evaluation with regression/ICE prevention focus. The file is scoped to `sources/rust/tests/ui/const-generics/generic_const_exprs` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: check-pass test; it is expected to type-check without codegen.
Harness directives visible in the source: //@ edition:2021; //@ check-pass

## Important APIs/Data Structures
Primary declarations and items:
- `line 12: pub struct Arr<T, const N: usize> {`
- `line 16: impl<T, const N: usize> Arr<T, N> {`
- `line 17: const ELEM: MaybeUninit<T> = MaybeUninit::uninit();`
- `line 18: const INIT: [MaybeUninit<T>; N] = [Self::ELEM; N]; // important for optimization of `new``
- `line 20: fn new() -> Self {`
- `line 25: pub struct BaFormatFilter<const N: usize> {}`
- `line 27: pub enum DigitalFilter<const N: usize>`
- `line 35: pub fn iirfilter_st_copy<const N: usize, const M: usize>(_: [f32; M]) -> DigitalFilter<N>`
- `line 44: pub fn zpk2tf_st<const N: usize>(_z: &Arr<f32, N>, _p: &Arr<f32, N>) -> BaFormatFilter<{ N + 1 }>`
- `line 51: fn main() {`
Compiler feature gates used: `generic_const_exprs`
Const-generic constructs worth tracking:
- generic const expressions: `{ N * 2 + 1 }`; `{ N * 2 }`; `{ N + 1 }`
- array lengths: `[MaybeUninit<T>; N]`; `[Self::ELEM; N]`; `[(); N * 2 + 1]`; `[(); N * 2]`; `[f32; M]`
- const generic arguments: `<T, const N: usize>`; `<const N: usize>`; `<{ N * 2 + 1 }>`; `<const N: usize, const M: usize>`; `::<f32, { N * 2 }>`
- where bounds: `where [()`
- associated constants: `::M`; `::ELEM`; `::INIT`; `::B`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.

## Dependencies
Source-level dependencies and harness links:
- `use core::mem::MaybeUninit`
The test references standard/core library items, usually for marker traits, intrinsics, pointer/reference forms, or compile-time size/alignment expressions.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.
- generic const expression normalization is sensitive to param-env and solver changes.
- the file captures a narrow historical regression and may fail by reintroducing an ICE rather than a normal diagnostic.

## Test/Build Signals
- Harness expectation: check-pass test; it is expected to type-check without codegen.
- Source size: 53 lines; expected diagnostic markers: 0; explicit directives: 2.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- The primary signal is successful checking/building/running under the UI harness configuration.
