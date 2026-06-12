# Research: sources/rust-clippy/tests/ui/unsafe_derive_deserialize.rs

## Purpose

This UI test covers `clippy::unsafe_derive_deserialize`, warning when `serde::Deserialize` is derived for types with unsafe constructors, unsafe methods, unsafe blocks, or safety-sensitive invariants.

## Important APIs/Data Structures

Primary lint surface: `clippy::unsafe_derive_deserialize`, `clippy::missing_safety_doc`. Functions: `new`, `unsafe_method`, `unsafe_block`, `inner_unsafe_fn`, `inner`, `new`, `unsafe_method`, `unsafe_block`, and 7 more. Structs: `A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, and 2 more. Macros: `uns`. Modules: `issue15120`. Imports and extern crates include `serde`, `serde::Deserialize`.

## Control Flow

`main` drives the primary positive and negative examples; modules such as `issue15120` isolate issue regressions and non-lint cases; macros `uns` create expansion-boundary cases; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 5 `//~` annotations.

## Dependencies

Code dependencies are local/std paths or listed extern crates: `serde`, `serde::Deserialize`. The fixture depends on `serde` derive behavior through `Deserialize`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unsafe_derive_deserialize.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe; unsafe code and raw pointers make automatic suggestions higher risk; derive macro output and trait semantics can shift diagnostic spans.

## Test/Build Signals

Important signals: 5 expected diagnostic annotations. Most common expected diagnostics: `you` (4), `v` (1). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
