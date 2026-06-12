# Research: sources/rust-clippy/tests/ui/unused_enumerate_index.rs

## Purpose

This UI test targets `clippy::unused_enumerate_index`, detecting `.enumerate()` where the index is discarded while avoiding non-iterator methods and index-using patterns.

## Important APIs/Data Structures

Primary lint surface: `clippy::map_identity`, `clippy::unused_enumerate_index`. Functions: `get_enumerate`, `main`, `enumerate`, `enumerate`, `next`, `size_hint`. Structs: `Dummy1`, `Dummy2`, `Dummy3`. Macros: `mac`, `mac2`. Imports and extern crates include `std::iter::Enumerate`.

## Control Flow

`main` drives the primary positive and negative examples; macros `mac`, `mac2` create expansion-boundary cases; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 8 `//~` annotations.

## Dependencies

Code dependencies are local/std paths or listed extern crates: `std::iter::Enumerate`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unused_enumerate_index.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe.

## Test/Build Signals

Important signals: 8 expected diagnostic annotations. Most common expected diagnostics: `unused_enumerate_index` (8). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
