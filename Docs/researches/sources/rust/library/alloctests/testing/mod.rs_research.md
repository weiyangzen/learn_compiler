# Research: sources/rust/library/alloctests/testing/mod.rs

## Purpose
Declares the shared testing helper modules available to the `alloctests` crate. It is the small module hub for crash, macro, ordering, and deterministic RNG utilities.

## Important APIs/Data Structures
The file declares `pub(crate) mod crash_test`, `pub(crate) mod macros`, `pub(crate) mod ord_chaos`, and `pub(crate) mod rng`.

## Control Flow
There is no runtime flow. During compilation, Rust loads the four sibling modules and makes their crate-private APIs available under `crate::testing`.

## Dependencies
Depends on the sibling files named in the module declarations. It has no external imports of its own.

## Integration Points
Used by tests and internal helper code that refer to `crate::testing::*`. It centralizes helper visibility without exposing them outside the crate.

## Risks
Renaming or moving any sibling helper breaks module resolution. Because everything is crate-private, integration is limited to this crate and cannot be reused by external tests without duplication.

## Test/Build Signals
Build success is the only direct signal. Failures appear as unresolved module or unresolved item errors in consumers.
