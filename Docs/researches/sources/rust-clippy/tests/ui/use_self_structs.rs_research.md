# Research: sources/rust-clippy/tests/ui/use_self_structs.rs

## Purpose

This UI test focuses `clippy::use_self` on recursive field types in struct definitions, checking generics, lifetimes, concrete substitutions, associated types, and valid `Self` usage.

## Important APIs/Data Structures

Primary lint surface: `clippy::use_self`, `clippy::type_complexity`. Functions: `main`. Structs: `Basic`, `BasicSelf`, `Generic`, `GenericSelf`, `MixedLifetimes`, `ConcreteType`, `ConcreteAndGeneric`, `ConcreteAndGenericSelf`, and 13 more. Enums: `Enum`, `EnumSelf`. Macros: `recursive_struct`. Imports and extern crates include `std::cell::RefCell`, `std::rc::{Rc, Weak}`.

## Control Flow

`main` drives the primary positive and negative examples; macros `recursive_struct` create expansion-boundary cases. Expected diagnostics are encoded with 12 `//~` annotations.

## Dependencies

Code dependencies are local/std paths or listed extern crates: `std::cell::RefCell`, `std::rc::{Rc, Weak}`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/use_self_structs.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe.

## Test/Build Signals

Important signals: 12 expected diagnostic annotations. Most common expected diagnostics: `use_self` (12). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
