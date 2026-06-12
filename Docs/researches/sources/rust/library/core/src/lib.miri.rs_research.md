# Research: sources/rust/library/core/src/lib.miri.rs

## Purpose

`lib.miri.rs` is a tiny alternate crate root used by bootstrap/Miri replacement logic. It presents a `no_std` facade that imports the real `core` crate under another name and re-exports it wholesale.

## Important APIs and Data Structures

- `#![no_std]` prevents linking `std`.
- `extern crate core as realcore;` imports the actual core crate as `realcore`.
- `pub use realcore::*;` re-exports the real core public surface.

## Control Flow

There is no runtime control flow. Compilation resolves this file as a replacement crate root in the Miri bootstrap path, then every public item is delegated to the imported real core crate.

## Dependencies

The file depends on the compiler/bootstrap mechanism referenced by the comment `MIRI_REPLACE_LIBRS_IF_NOT_TEST`. It depends directly on an externally provided `core` crate and on normal Rust re-export behavior.

## Integration Points

This file integrates with Miri or bootstrap builds that need to replace `lib.rs` without redefining core. The facade lets code compile against a crate that looks like `core` while implementation and documentation remain in the real core crate.

## Risks

Because the file re-exports everything, any mismatch in crate resolution can cause recursive or missing-core failures. The facade intentionally contains no feature attributes, lang items, or module declarations from `lib.rs`; it only works in the specific replacement context where `realcore` is already available.

## Test and Build Signals

Relevant signals are Miri/bootstrap builds that use the replacement path, successful resolution of `realcore`, and tests confirming public `core` names remain available through this facade. Ordinary `core` builds should continue to use `lib.rs`, not this file.
