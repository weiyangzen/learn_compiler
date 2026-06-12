# Research: sources/rust/tests/ui/const-generics/polymorphic-drop-shim.rs

## Purpose
This Rust UI test exercises const generics UI coverage. The file is scoped to `sources/rust/tests/ui/const-generics` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: build-pass test; it is expected to build successfully.
Harness directives visible in the source: //@ compile-flags: -Zinline-mir=yes --crate-type=lib; //@ build-pass

## Important APIs/Data Structures
Primary declarations and items:
- `line 6: pub struct Foo<T, const N: usize>([T; N]);`
- `line 8: pub struct Dorp {}`
- `line 10: impl Drop for Dorp {`
- `line 11: fn drop(&mut self) {}`
Const-generic constructs worth tracking:
- array lengths: `[T; N]`
- const generic arguments: `<T, const N: usize>`; `<const M: usize>`
- associated constants: `::M`

## Control Flow
There is no meaningful runtime control flow beyond item definition and type checking. The harness mainly exercises parsing, lowering, trait solving, const-evaluatability, and diagnostics during compilation.

## Dependencies
Source-level dependencies and harness links:
- `use std::mem::ManuallyDrop`
The test references standard/core library items, usually for marker traits, intrinsics, pointer/reference forms, or compile-time size/alignment expressions.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- the main risk is accidental broadening or narrowing of accepted const-generic syntax and diagnostics.

## Test/Build Signals
- Harness expectation: build-pass test; it is expected to build successfully.
- Source size: 18 lines; expected diagnostic markers: 0; explicit directives: 2.
- The primary signal is successful checking/building/running under the UI harness configuration.
