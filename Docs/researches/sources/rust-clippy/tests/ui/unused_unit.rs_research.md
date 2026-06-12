# Research: sources/rust-clippy/tests/ui/unused_unit.rs

## Purpose

This revisioned UI test covers `clippy::unused_unit` in return types, bounds, closures, trait impls, edition-specific syntax, and JSON/rustfix-sensitive replacement spans.

## Important APIs/Data Structures

Primary lint surface: `clippy::unused_unit`, `clippy::from_over_into`, `clippy::no_effect`, `clippy::needless_return` and related diagnostics. Functions: `get_unit`, `into`, `redundant`, `redundant`, `return_unit`, `main`, `foo`, `test`, and 11 more. Structs: `Unitter`, `UnitStruct`. Traits: `Trait`, `Unit`, `Convert`. Macros: `foo`, `e`. Modules: `issue9748`, `issue9949`, `issue14577`, `pr14962`, `issue15035`.

## Control Flow

`main` drives the primary positive and negative examples; modules such as `issue9748`, `issue9949`, `issue14577`, `pr14962`, and 1 more isolate issue regressions and non-lint cases; macros `foo`, `e` create expansion-boundary cases; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 20 `//~` annotations.

## Dependencies

UI directives/features: `revisions: edition2021 edition2024`, `[edition2021] edition:2021`, `[edition2024] edition:2024`, `[feature(custom_inner_attributes)`, `[feature(closure_lifetime_binder)`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unused_unit.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe; revision-specific edition behavior can change parsing, macro semantics, or panic formatting; negative examples are as important as lint hits and guard against false positives.

## Test/Build Signals

Important signals: revision matrix; edition-specific compile modes; 20 expected diagnostic annotations. Most common expected diagnostics: `unused_unit` (20). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
