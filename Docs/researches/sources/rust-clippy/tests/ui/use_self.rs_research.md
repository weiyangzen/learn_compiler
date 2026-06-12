# Research: sources/rust-clippy/tests/ui/use_self.rs

## Purpose

This broad UI test covers `clippy::use_self` across impl return types, constructors, lifetimes, tuple structs, nested impls, enums, const generics, macros, derives, traits, and unsafe transmute cases.

## Important APIs/Data Structures

Primary lint surface: `clippy::use_self`, `clippy::should_implement_trait`, `clippy::upper_case_acronyms`, `clippy::from_over_into` and related diagnostics. Functions: `main`, `new`, `test`, `default`, `new`, `test`, `default`, `foo`, and 69 more. Structs: `Foo`, `Foo`, `Foo`, `Foo`, `TS`, `Foo`, `A`, `Foo`, and 28 more. Enums: `Enum`, `Foo`, `Something`, `Foo`, `E`, `E`. Traits: `IntoBytes`, `Trait`, `Test`, `T`, `From`, `TryFrom`, `Foo`, `Foo`, and 4 more. Macros: `use_self_expand`, `macro_inner_item`. Modules: `use_self`, `better`, `lifetimes`, `issue2894`, `existential`, `tuple_structs`, `macros`, `nesting`, and 26 more. Imports and extern crates include `proc_macro_derive`, `self::Foo`, `self::Enum::*`, `std::ops::Range`, `std::convert::Into`, `Something::*`, `serde::Serialize`, `std::cell::RefCell`.

## Control Flow

`main` drives the primary positive and negative examples; modules such as `use_self`, `better`, `lifetimes`, `issue2894`, and 30 more isolate issue regressions and non-lint cases; macros `use_self_expand`, `macro_inner_item` create expansion-boundary cases; async functions or blocks check behavior after async lowering; match expressions cover branch-sensitive diagnostics; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 42 `//~` annotations.

## Dependencies

UI directives/features: `aux-build:proc_macro_derive.rs`, `[feature(adt_const_params)`, `[feature(unsized_const_params)`. Code dependencies are local/std paths or listed extern crates: `proc_macro_derive`, `self::Foo`, `self::Enum::*`, `std::ops::Range`, `std::convert::Into`, `Something::*`, `serde::Serialize`, `std::cell::RefCell`. Auxiliary proc-macro crates are used only where the file declares them.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/use_self.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe; proc-macro spans must be preserved so diagnostics do not target generated code incorrectly; unsafe code and raw pointers make automatic suggestions higher risk; derive macro output and trait semantics can shift diagnostic spans; async lowering can hide awaits or move them into generated state machines; the high number of expected diagnostics makes the file sensitive to diagnostic wording and span drift; negative examples are as important as lint hits and guard against false positives.

## Test/Build Signals

Important signals: auxiliary crate build; 42 expected diagnostic annotations. Most common expected diagnostics: `use_self` (42). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
