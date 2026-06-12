# Research: sources/rust/compiler/rustc_trait_selection/src/lib.rs

## Purpose
This is the crate root for `rustc_trait_selection`. It enables required unstable Rust features, sets a recursion limit for rustdoc, and exposes the crate's main modules: error reporting, typed diagnostics, inference extensions, opaque type helpers, region handling, the next trait solver bridge, and legacy/current trait utilities.

## Important APIs and Data Structures
- Public modules: `error_reporting`, `errors`, `infer`, `opaque_types`, `regions`, `solve`, and `traits`.
- Crate features include `associated_type_defaults`, `default_field_values`, `deref_patterns`, `hash_set_entry`, `iterator_try_reduce`, `try_blocks`, `unwrap_infallible`, and others needed by implementation modules.
- `#![recursion_limit = "512"]` is explicitly set for rustdoc.

## Control Flow
There is no runtime control flow in this file. Its role is compile-time module wiring and feature gating.

## Dependencies
Dependencies are implicit through the exposed modules. The crate root itself depends only on compiler feature gates and module declarations.

## Integration Points
Downstream compiler crates import functionality through these public modules. The `solve` module exposes next-solver APIs, `traits` exposes selection/fulfillment support, and `errors`/`error_reporting` provide diagnostic construction and emission.

## Risks
Changing module visibility or feature gates can break broad compiler integration. Removing a feature gate before all usages are gone causes build failures; exposing or hiding modules changes crate API assumptions inside rustc.

## Test and Build Signals
The main signal is successful compiler build/check. Rustdoc generation is relevant because of the recursion-limit note. Any module rename or visibility change should be reflected by crate-wide compile errors.
