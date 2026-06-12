# Research: sources/rust-clippy/tests/ui/unnecessary_to_owned.rs

## Purpose

This broad UI test exercises `clippy::unnecessary_to_owned` for `.to_owned()`, `.to_string()`, `cloned`, and ownership conversions that can borrow instead, with many trait and collection edge cases.

## Important APIs/Data Structures

Primary lint surface: `clippy::manual_async_fn`, `clippy::needless_borrow`, `clippy::needless_borrows_for_generic_args`, `clippy::needless_lifetimes` and related diagnostics. Functions: `deref`, `as_ref`, `to_string`, `join`, `main`, `require_c_str`, `require_os_str`, `require_path`, and 79 more. Structs: `X`, `Opaque`, `Y`, `View`, `RenderWindow`, `View`, `RenderWindow`, `Bytes`, and 7 more. Enums: `FileType`. Traits: `Abstracted`, `SetExt`. Macros: `arg_from_macro`, `string_from_utf8_from_macro`. Modules: `issue_8507`, `issue_8759`, `issue_8759_variant`, `issue_9317`, `issue_9351`, `issue_9504`, `issue_9771a`, `issue_9771b`, and 4 more. Imports and extern crates include `std::borrow::Cow`, `std::ffi::{CStr, CString, OsStr, OsString}`, `std::ops::Deref`, `std::ops::Deref`, `std::path::{Path, PathBuf}`, `std::marker::PhantomData`, `std::fmt::Display`, `std::ops::Deref`, and 5 more.

## Control Flow

`main` drives the primary positive and negative examples; modules such as `issue_8507`, `issue_8759`, `issue_8759_variant`, `issue_9317`, and 8 more isolate issue regressions and non-lint cases; macros `arg_from_macro`, `string_from_utf8_from_macro` create expansion-boundary cases; async functions or blocks check behavior after async lowering; match expressions cover branch-sensitive diagnostics; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 83 `//~` annotations.

## Dependencies

Code dependencies are local/std paths or listed extern crates: `std::borrow::Cow`, `std::ffi::{CStr, CString, OsStr, OsString}`, `std::ops::Deref`, `std::ops::Deref`, `std::path::{Path, PathBuf}`, `std::marker::PhantomData`, `std::fmt::Display`, `std::ops::Deref`, `core::future::{Future, IntoFuture}`, `std::borrow::Borrow`, and 3 more.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_to_owned.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe; async lowering can hide awaits or move them into generated state machines; the high number of expected diagnostics makes the file sensitive to diagnostic wording and span drift; negative examples are as important as lint hits and guard against false positives.

## Test/Build Signals

Important signals: 83 expected diagnostic annotations. Most common expected diagnostics: `unnecessary_to_owned` (78), `redundant_clone` (5). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
