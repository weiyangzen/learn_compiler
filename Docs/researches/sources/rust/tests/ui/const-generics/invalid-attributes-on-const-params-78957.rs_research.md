# Research: sources/rust/tests/ui/const-generics/invalid-attributes-on-const-params-78957.rs

## Purpose
This Rust UI test exercises const generics UI coverage. The file is scoped to `sources/rust/tests/ui/const-generics` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
No explicit `//@` harness directive appears in the source; the test is driven by the source shape and any companion UI expectation files.

## Important APIs/Data Structures
Primary declarations and items:
- `line 6: pub struct Foo<#[inline] const N: usize>;`
- `line 8: pub struct Bar<#[cold] const N: usize>;`
- `line 11: pub struct Baz<#[repr(C)] const N: usize>;`
- `line 14: pub struct Foo2<#[inline] 'a>(PhantomData<&'a ()>);`
- `line 16: pub struct Bar2<#[cold] 'a>(PhantomData<&'a ()>);`
- `line 19: pub struct Baz2<#[repr(C)] 'a>(PhantomData<&'a ()>);`
- `line 22: pub struct Foo3<#[inline] T>(PhantomData<T>);`
- `line 24: pub struct Bar3<#[cold] T>(PhantomData<T>);`
- `line 27: pub struct Baz3<#[repr(C)] T>(PhantomData<T>);`
- `line 30: fn main() {}`
Const-generic constructs worth tracking:
- const generic arguments: `<#[inline] const N: usize>`; `<#[cold] const N: usize>`; `<#[repr(C)] const N: usize>`
- associated constants: `::P`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 7: ^ ERROR attribute cannot be used on`
- `line 9: ^ ERROR attribute cannot be used on`
- `line 10: | WARN previously accepted`
- `line 12: ^ ERROR attribute should be applied to a struct, enum, or union`
- `line 15: ^ ERROR attribute cannot be used on`
- `line 17: ^ ERROR attribute cannot be used on`
- `line 18: | WARN previously accepted`
- `line 20: ^ ERROR attribute should be applied to a struct, enum, or union`
- Additional expected diagnostics are present (4 more).

## Dependencies
Source-level dependencies and harness links:
- `use std::marker::PhantomData`
The test references standard/core library items, usually for marker traits, intrinsics, pointer/reference forms, or compile-time size/alignment expressions.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 30 lines; expected diagnostic markers: 12; explicit directives: 0.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.
