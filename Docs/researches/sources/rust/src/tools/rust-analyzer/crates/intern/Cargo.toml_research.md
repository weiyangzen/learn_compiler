# Research: sources/rust/src/tools/rust-analyzer/crates/intern/Cargo.toml

## Purpose
This manifest defines the `intern` crate, rust-analyzer's global `Arc`-based object interning infrastructure. It disables doctests and declares a `prevent-gc` feature for turning off garbage collection behavior.

## Important APIs and Data Structures
The manifest names the crate `intern`, version `0.0.0`, and describes it as global object interning infrastructure. The relevant exposed APIs are implemented in source files listed by the crate root: `Interned`, `InternedRef`, `InternedSlice`, `InternedSliceRef`, `GarbageCollector`, and `Symbol`.

## Control Flow
Cargo uses this manifest to compile the library with workspace metadata, workspace lints, and dependency versions. No binary targets are defined. The optional feature `prevent-gc` is consumed by runtime code in the garbage collector.

## Dependencies
The crate depends on `dashmap`, `hashbrown`, `rustc-hash`, `triomphe`, `rayon`, and `arrayvec`. These dependencies support concurrent interning maps, raw table access, fast hashing, reference-counted thin arcs, parallel sweeping, and stack-allocated strings.

## Integration Points
Other rust-analyzer crates use `intern` for symbols, compact interned handles, and GC-aware value sharing. The workspace lint configuration and shared dependency versions keep it aligned with the rest of rust-analyzer.

## Risks
Changing dependencies or features affects low-level unsafe and concurrent code. The `prevent-gc` feature can mask collection bugs during builds that enable it. Since doctests are disabled, API examples in comments are not automatically checked.

## Test/Build Signals
Build with `cargo test -p intern` exercises source-level unit tests. Feature-specific behavior should be checked with and without `--features prevent-gc` where relevant.
