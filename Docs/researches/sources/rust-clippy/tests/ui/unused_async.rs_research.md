# Research: sources/rust-clippy/tests/ui/unused_async.rs

## Purpose

This UI test exercises `clippy::unused_async` for async functions that never await directly, while checking trait methods, nested async blocks, futures, and pinning-related exceptions.

## Important APIs/Data Structures

Primary lint surface: `clippy::unused_async`, `clippy::no_effect`. Functions: `async_block_await`, `normal_block_await`, `do_something`, `do_something`, `f`, `f2`, `f3`, `needs_async_fn`, and 18 more. Structs: `Wrap`, `S`. Traits: `HasAsyncMethod`, `AsyncTrait`, `Action`. Macros: `async_trait_impl`. Modules: `issue10800`, `issue10459`, `issue9695`, `issue13466`, `issue14704`, `issue15305`, `issue16835`. Imports and extern crates include `std::future::Future`, `std::pin::Pin`, `std::future::ready`, `std::future::Future`, `std::future::Future`, `std::sync::Arc`.

## Control Flow

`main` drives the primary positive and negative examples; modules such as `issue10800`, `issue10459`, `issue9695`, `issue13466`, and 3 more isolate issue regressions and non-lint cases; macros `async_trait_impl` create expansion-boundary cases; async functions or blocks check behavior after async lowering; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 4 `//~` annotations.

## Dependencies

Code dependencies are local/std paths or listed extern crates: `std::future::Future`, `std::pin::Pin`, `std::future::ready`, `std::future::Future`, `std::future::Future`, `std::sync::Arc`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unused_async.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe; async lowering can hide awaits or move them into generated state machines; receiver and projection forms can make apparent non-use semantically meaningful.

## Test/Build Signals

Important signals: 4 expected diagnostic annotations. Most common expected diagnostics: `unused_async` (4). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
