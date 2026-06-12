# Research: sources/rust-clippy/tests/ui/use_self_trait.rs

## Purpose

This UI test focuses `clippy::use_self` in trait implementations, checking references, mutable references, boxed values, return types, associated calls, and operator trait impls.

## Important APIs/Data Structures

Primary lint surface: `clippy::use_self`, `clippy::should_implement_trait`, `clippy::boxed_local`. Functions: `refs`, `ref_refs`, `mut_refs`, `nested`, `vals`, `refs`, `ref_refs`, `mut_refs`, and 26 more. Structs: `Bad`, `Good`, `Foo`. Traits: `SelfTrait`, `NameTrait`, `FooTrait`, `Error`. Macros: `parse_ip_impl`. Modules: `impl_in_macro`, `full_path_replacement`. Imports and extern crates include `std::ops::Mul`.

## Control Flow

`main` drives the primary positive and negative examples; modules such as `impl_in_macro`, `full_path_replacement` isolate issue regressions and non-lint cases; macros `parse_ip_impl` create expansion-boundary cases; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 16 `//~` annotations.

## Dependencies

Code dependencies are local/std paths or listed extern crates: `std::ops::Mul`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/use_self_trait.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe; derive macro output and trait semantics can shift diagnostic spans; negative examples are as important as lint hits and guard against false positives.

## Test/Build Signals

Important signals: 16 expected diagnostic annotations. Most common expected diagnostics: `use_self` (16). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
