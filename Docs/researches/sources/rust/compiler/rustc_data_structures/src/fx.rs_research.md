# Research: sources/rust/compiler/rustc_data_structures/src/fx.rs

## Purpose

`fx.rs` centralizes rustc's fast hash collection aliases and macros for ID-keyed hash and index collections.

## Important APIs/Data Structures

- Re-exports `FxBuildHasher`, `FxHashMap`, `FxHashSet`, and `FxHasher` from `rustc_hash`.
- Type aliases include `StdEntry`, `FxIndexMap`, `FxIndexSet`, `IndexEntry`, and `IndexOccupiedEntry`.
- Re-exports `indexmap::set::MutableValues`.
- Macros `define_id_collections!` and `define_stable_id_collections!` generate typed collection aliases.
- `default` module re-exports standard hash map/set types under default hasher names.

## Control Flow

Most of the file is aliasing and macro expansion. Users import canonical rustc collection names from this module, or invoke macros to define local aliases specialized for a key type and hasher.

## Dependencies

It depends on `rustc_hash` and `indexmap` and exports macros at crate level with `#[macro_export]`.

## Integration Points

This is a widely used collection facade throughout rustc, ensuring consistent hasher choice and indexmap behavior.

## Risks

Fx hashing is optimized for speed, not adversarial input resistance. Macro exports create public names, so changes to generated alias shape can break downstream compiler crates.

## Test/Build Signals

Signals are broad compiler builds. Focused checks should verify macro expansion in crates that use ID collections and indexmap/set aliases.
