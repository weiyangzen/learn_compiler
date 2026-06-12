# Research: sources/rust-clippy/tests/ui/uninit_vec.rs

## Purpose

This UI test exercises `clippy::uninit_vec` by pairing `Vec::with_capacity` with `set_len` across local variables, wrappers, generic parameter environments, and `MaybeUninit`-compatible element types.

## Important APIs/Data Structures

Primary lint surface: `clippy::uninit_vec`. Functions: `requires_paramenv`, `main`, `polymorphic`, `poly_maybe_uninit`, `nested_union`, `recursive_union`, `union_in_enum`. Structs: `MyVec`, `Recursive`. Enums: `Enum`. Unions: `MyOwnMaybeUninit`. Imports and extern crates include `std::cell::UnsafeCell`, `std::mem::MaybeUninit`.

## Control Flow

`main` drives the primary positive and negative examples. Expected diagnostics are encoded with 15 `//~` annotations.

## Dependencies

Code dependencies are local/std paths or listed extern crates: `std::cell::UnsafeCell`, `std::mem::MaybeUninit`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/uninit_vec.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

unsafe code and raw pointers make automatic suggestions higher risk; initialization validity depends on type layout and uninhabited or zero-sized details; negative examples are as important as lint hits and guard against false positives.

## Test/Build Signals

Important signals: 15 expected diagnostic annotations. Most common expected diagnostics: `uninit_vec` (15). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
