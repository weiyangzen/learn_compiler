# Research: sources/rust/compiler/rustc_index/Cargo.toml

## Purpose

This manifest defines the `rustc_index` crate, which provides typed indices, typed vectors/slices, bit sets, and interval structures used throughout the compiler.

## Important APIs/Data Structures

The manifest itself exposes no Rust APIs, but it configures feature availability for public APIs in `lib.rs`, `bit_set.rs`, `interval.rs`, `vec.rs`, `slice.rs`, and `idx.rs`. The default `nightly` feature enables serialization derives, smallvec-backed interval support, and nightly-only range/step helpers.

## Control Flow

Cargo builds the crate with edition 2024 and enables the `nightly` feature by default. Optional dependencies are activated through features: `rustc_macros`, `rustc_serialize`, and `smallvec` are all tied to `nightly`.

## Dependencies

Dependencies are `rustc_index_macros`, optional `rustc_macros`, optional `rustc_serialize`, and optional `smallvec`. The `rustc_randomized_layouts` feature affects layout-size assertions in `lib.rs`.

## Integration Points

`rustc_index` is a foundational compiler crate. Other crates use `IndexVec`, `IndexSlice`, `Idx`, bit sets, interval sets, and the re-exported `newtype_index!` macro.

## Risks

Feature changes can remove interval support or serialization implementations expected by rustc. Dependency updates can affect layout, proc-macro expansion, or small vector behavior.

## Test/Build Signals

Build signals include successful default-feature compilation, optional non-nightly compilation, and tests/benches in `src/bit_set/tests.rs`, `src/interval/tests.rs`, and `src/vec/tests.rs`.
