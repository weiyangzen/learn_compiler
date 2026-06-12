# Research: sources/rust/compiler/rustc_type_ir/src/data_structures/mod.rs

## Purpose

`data_structures/mod.rs` centralizes small data-structure aliases and cfg-dependent re-exports used by `rustc_type_ir`.

## Important APIs and Data Structures

- Re-exports `ena::unify::{NoError, UnifyKey, UnifyValue}`.
- Aliases `HashMap` and `HashSet` to `rustc_hash` Fx variants.
- Aliases `IndexMap` and `IndexSet` with `FxBuildHasher`.
- Re-exports `DelayedMap` and `DelayedSet`.
- Re-exports `SsoHashMap`, `SsoHashSet`, and `ensure_sufficient_stack` from either rustc internals or standard-library fallbacks.

## Control Flow

There is no runtime control flow beyond `ensure_sufficient_stack`. At compile time, `cfg(feature = "nightly")` selects rustc's small-size optimized maps/sets and stack growth helper. Without nightly, it falls back to standard `HashMap`/`HashSet` and an inline wrapper that directly runs the closure.

## Dependencies

The module depends on `ena`, `rustc_hash`, `indexmap`, the sibling `delayed_map` module, and optionally `rustc_data_structures`.

## Integration Points

Other `rustc_type_ir` modules import containers through this module to avoid scattering feature-gated aliases and hasher choices throughout the crate.

## Risks

Nightly and non-nightly builds use different concrete map/set implementations, so performance and iteration characteristics may differ. The non-nightly `ensure_sufficient_stack` fallback does not actually grow the stack.

## Test and Build Signals

Signals include successful compilation with and without the `nightly` feature, trait solver and folding code using these aliases without type mismatches, and no stack-overflow regressions in nightly builds where stack growth is expected.
