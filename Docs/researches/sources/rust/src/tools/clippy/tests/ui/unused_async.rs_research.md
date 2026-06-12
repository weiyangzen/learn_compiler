# Research: sources/rust/src/tools/clippy/tests/ui/unused_async.rs

## Purpose
Clippy UI regression fixture for `unused_async` with supporting coverage for `no_effect`, `incomplete_features`, `dead_code`. The file is 147 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unused_async`, `no_effect`, `incomplete_features`, `dead_code`, `unused_must_use`.
- Crate attributes/directives include: `warn(clippy::unused_async)`, `allow(incomplete_features)`.
- Functions: `async_block_await`, `normal_block_await`, `do_something`, `f`, `f2`, `f3`, `needs_async_fn`, `test`, `from`, `takes_fut`, `unused_async`, `fp`, and 9 more.
- Types and traits: `Wrap`, `S`, `HasAsyncMethod`, `AsyncTrait`, `Action`.
- Modules/macros: `issue10800`, `issue10459`, `issue9695`, `issue13466`, `issue14704`, `issue15305`, `issue16835`, `async_trait_impl`.
- Method-call surface under test includes: `into`, `unused`.
- Macro-call surface includes: `macro_rules`, `async_trait_impl`, `todo`, `unimplemented`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `async_block_await`, `normal_block_await`, `do_something`, `f`, `f2`, and 15 more isolate individual cases; modules `issue10800`, `issue10459`, `issue9695`, `issue13466`, `issue14704`, and 2 more group issue regressions or special environments; macros `async_trait_impl` exercise expansion/span handling.

## Dependencies
This file depends on the following in-file imports, extern crates, or compiletest aux builds:
- `std::future::Future`
- `std::pin::Pin`

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.
- Macro expansion and span provenance are explicit integration points for diagnostic placement.

## Risks
- Broad fixture coverage means small source edits can affect many expected diagnostic spans.

## Test/build signals
- Expected diagnostics are encoded with 4 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
