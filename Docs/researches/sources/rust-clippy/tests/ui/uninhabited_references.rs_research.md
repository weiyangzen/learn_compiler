# Research: sources/rust-clippy/tests/ui/uninhabited_references.rs

## Purpose

This UI test targets `clippy::uninhabited_references`, including references to `Infallible`, references to the never type, macro-generated functions, and dereferences that expose uninhabited values.

## Important APIs/Data Structures

Primary lint surface: `clippy::uninhabited_references`, `clippy::missing_transmute_annotations`. Functions: `ret_uninh_ref`, `main`. Macros: `ret_something`.

## Control Flow

`main` drives the primary positive and negative examples; macros `ret_something` create expansion-boundary cases. Expected diagnostics are encoded with 4 `//~` annotations.

## Dependencies

UI directives/features: `[feature(never_type)`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/uninhabited_references.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe; unsafe code and raw pointers make automatic suggestions higher risk.

## Test/Build Signals

Important signals: 4 expected diagnostic annotations. Most common expected diagnostics: `uninhabited_references` (4). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
