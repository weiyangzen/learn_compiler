# Research: sources/rust-clippy/tests/ui/unused_self.rs

## Purpose

This UI test exercises `clippy::unused_self` across receiver forms including by-value, references, mutable references, pinned receivers, boxed receivers, trait impls, and methods that use other parameters only.

## Important APIs/Data Structures

Primary lint surface: `clippy::unused_self`, `clippy::boxed_local`, `clippy::fn_params_excessive_bools`, `clippy::collapsible_if`. Functions: `unused_self_move`, `unused_self_ref`, `unused_self_mut_ref`, `unused_self_pin_ref`, `unused_self_pin_mut_ref`, `unused_self_pin_nested`, `unused_self_box`, `unused_with_other_used_args`, and 22 more. Structs: `A`, `A`, `B`, `C`, `D`, `E`, `A`, `A`. Traits: `B`. Modules: `unused_self`, `unused_self_allow`, `used_self`, `not_applicable`. Imports and extern crates include `std::pin::Pin`, `std::sync::{Arc, Mutex}`, `std::pin::Pin`, `std::fmt`.

## Control Flow

`main` drives the primary positive and negative examples; modules such as `unused_self`, `unused_self_allow`, `used_self`, `not_applicable` isolate issue regressions and non-lint cases; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 9 `//~` annotations.

## Dependencies

Code dependencies are local/std paths or listed extern crates: `std::pin::Pin`, `std::sync::{Arc, Mutex}`, `std::pin::Pin`, `std::fmt`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unused_self.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

receiver and projection forms can make apparent non-use semantically meaningful.

## Test/Build Signals

Important signals: 9 expected diagnostic annotations. Most common expected diagnostics: `unused_self` (9). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
