# Research: sources/rust-clippy/tests/ui/async_yields_async.rs

## Purpose
Clippy UI fixture for compile-test diagnostics and suggestion stability; directly names Clippy lints such as `async_yields_async`, `redundant_async_block`, and `let_underscore_future`.

## Important APIs/Data Structures
functions: `poll`, `custom_future_type_ctor`, `f`, `main`, `check_expect_suppression`, `issue15552`, `bar`, and `add`; structs: `CustomFutureType`; macro invocations/definitions: `println!`, `macro_rules!`, and `call_bar!`; crate/item attributes include `warn(clippy::async_yields_async)`, `allow(clippy::redundant_async_block)`, `rustfmt::skip`, `allow(dead_code)`, `expect(clippy::async_yields_async)`, and `allow(clippy::let_underscore_future)`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases; async blocks/functions are present so the fixture covers lowered future state and await-sensitive lint logic; macro definitions or expansions create syntax that the lint must inspect after expansion; branching and loop constructs are intentionally shaped to expose the lint edge cases.

## Dependencies
uses `core::future::Future`, `core::pin::Pin`, `core::task::{Context, Poll}`, `std::future::{Future, Ready}`, `std::ops::Add`, `std::pin::Pin`, and `std::task::{Context, Poll}`.

## Integration Points
compile-test directives are embedded, including `//~^^^^ async_yields_async`, `//~^^ async_yields_async`, `//~^ async_yields_async`, and `//~| async_yields_async`; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 2562 bytes across 121 lines.
