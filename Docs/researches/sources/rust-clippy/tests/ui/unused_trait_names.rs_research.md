# Research: sources/rust-clippy/tests/ui/unused_trait_names.rs

## Purpose

This UI test targets `clippy::unused_trait_names`, checking trait imports used only for method resolution and suggesting underscore imports while preserving explicitly named uses.

## Important APIs/Data Structures

Primary lint surface: `clippy::unused_trait_names`, `clippy::msrv`. Functions: `main`, `bad`, `good`, `used_good`, `multi_bad`, `multi_good`, `renamed_bad`, `multi_renamed_bad`, and 25 more. Structs: `MyStruct`. Traits: `MyTrait`, `Foo`. Macros: `foo`. Modules: `pub_good`, `used_mod_good`, `mod_import_bad`, `nested_mod_used_good1`, `foo`, `nested_mod_used_good2`, `foo`, `nested_mod_used_good3`, and 14 more. Imports and extern crates include `proc_macros`, `std::any::Any`, `std::any::Any as _`, `std::any::Any`, `std::any::{self, Any, TypeId}`, `std::any::{self, Any as _, TypeId}`, `std::any::Any as MyAny`, `std::any::{Any as MyAny, TypeId as MyTypeId}`, and 25 more.

## Control Flow

`main` drives the primary positive and negative examples; modules such as `pub_good`, `used_mod_good`, `mod_import_bad`, `nested_mod_used_good1`, and 18 more isolate issue regressions and non-lint cases; macros `foo` create expansion-boundary cases; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 9 `//~` annotations.

## Dependencies

UI directives/features: `aux-build:proc_macros.rs`, `[feature(decl_macro)`. Code dependencies are local/std paths or listed extern crates: `proc_macros`, `std::any::Any`, `std::any::Any as _`, `std::any::Any`, `std::any::{self, Any, TypeId}`, `std::any::{self, Any as _, TypeId}`, `std::any::Any as MyAny`, `std::any::{Any as MyAny, TypeId as MyTypeId}`, `std::any::Any`, `std::any::Any`, and 23 more. Auxiliary proc-macro crates are used only where the file declares them.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unused_trait_names.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe; proc-macro spans must be preserved so diagnostics do not target generated code incorrectly; negative examples are as important as lint hits and guard against false positives.

## Test/Build Signals

Important signals: auxiliary crate build; 9 expected diagnostic annotations. Most common expected diagnostics: `unused_trait_names` (8), `unused` (1). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
