# Research: sources/rust/compiler/rustc_data_structures/src/lib.rs

## Purpose
This is the crate root for `rustc_data_structures`, exporting reusable compiler data structures and small utilities while declaring unstable Rust features required by the crate.

## Important APIs/Data Structures
The file re-exports public dependencies such as `AtomicRef`, `ena` modules, `hashbrown::hash_table`, `rustc_index::static_assert_size`, `either`, `indexmap`, `smallvec`, and `thin_vec`. It exposes many public modules, including all files in this work item. Utility APIs include `outline`, `defer`, `OnDrop`, `FatalErrorMarker`, `make_display`, and `external_bitflags_debug!`.

## Control Flow
Most work is module declaration and feature gating. `outline` runs a closure in a cold non-inlined frame. `defer` creates an `OnDrop` wrapper that invokes its closure unless `disable` consumes and clears it. `make_display` wraps a formatter closure in an anonymous `Display` implementor.

## Dependencies
The crate depends on many rustc-internal and external support crates declared elsewhere; this file directly imports `std::fmt`.

## Integration Points
All downstream compiler crates import data structures through this crate root. `FatalErrorMarker` is used by parallel panic handling in `sync/parallel.rs`.

## Risks
The crate uses many unstable features and internal attributes, so it is tightly coupled to the compiler toolchain. `OnDrop::disable` consumes self, which is intentional but easy to overlook.

## Test/Build Signals
Build success validates feature gates and module exports. Individual modules provide focused tests; this root has no direct unit tests.
