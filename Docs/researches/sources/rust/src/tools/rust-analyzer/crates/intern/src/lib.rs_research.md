# Research: sources/rust/src/tools/rust-analyzer/crates/intern/src/lib.rs

## Purpose
This crate root defines the public surface of rust-analyzer's interning crate. It organizes GC, single-value interning, slice interning, and symbol interning behind a compact set of re-exports.

## Important APIs and Data Structures
The root declares modules `gc`, `intern`, `intern_slice`, and `symbol`. It re-exports `GarbageCollector`, GC visitor traits, `InternStorage`, `Internable`, `Interned`, `InternedRef`, `impl_internable`, `InternSliceStorage`, `InternedSlice`, `InternedSliceRef`, `SliceInternable`, `impl_slice_internable`, and `Symbol`. It also re-exports the symbol module as `sym`.

## Control Flow
There is no runtime control flow. The file shapes module visibility and public imports for downstream crates.

## Dependencies
The root depends only on sibling modules. Its source-level purpose is to hide implementation modules while exposing the intended API.

## Integration Points
Downstream crates import `intern::{Symbol, sym, Interned, ...}` from here. Any change to re-exports is an API change for the rust-analyzer workspace and external users of the crate.

## Risks
Removing or renaming re-exports breaks callers even if underlying modules still compile. Because implementation modules are private, this file is the choke point for public API expansion.

## Test/Build Signals
Build failures in dependent crates are the main signal for API changes. `cargo test -p intern` plus workspace builds catch broken re-exports.
