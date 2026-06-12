# Research: sources/rust/src/tools/rust-analyzer/crates/intern/src/symbol.rs

## Purpose
This file implements flexible string symbol interning. It supports compile-time symbols that are never freed and runtime interned strings that are reference-counted and removed from the global map when no external symbols remain.

## Important APIs and Data Structures
`Symbol` is the public handle and stores a `TaggedArcPtr`. `TaggedArcPtr` is a thin pointer to a pointer-to-`str`, with the low alignment bit tagging whether the backing storage is a static symbol or an `Arc<Box<str>>`. `MAP` is a lazily initialized `DashMap<Symbol, ()>`. APIs include `Symbol::intern`, `Symbol::empty`, `Symbol::as_str`, `Clone`, `Drop`, `Debug`, and `Display`.

## Control Flow
`Symbol::intern` initializes the map with static symbols, locks the appropriate shard, finds an existing symbol by string value or inserts a new `Arc<Box<str>>`, then returns a cloned symbol. Cloning increases the arc refcount only for runtime symbols. Dropping a runtime symbol checks whether only the dropping symbol and map entry remain; if so it removes the map entry, takes ownership of the arc, and may shrink the shard.

## Dependencies
The module depends on DashMap raw shards, `hashbrown::RawTable`, `rustc_hash::FxHasher`, `triomphe::Arc`, pointer-tagging APIs, and the generated/static symbol list in `symbol::symbols`.

## Integration Points
`Symbol` is re-exported by the crate root and used across rust-analyzer for identifiers, keywords, macro variables, and generated names. Static symbols in `symbols.rs` are represented with the same handle type, allowing equality/hash behavior to work uniformly across static and runtime values.

## Risks
The implementation relies on layout assertions between `Box<str>`, `&str`, `Arc<Box<str>>`, and tagged pointers. Pointer tagging in the low bit assumes sufficient alignment. Refcount manipulation through `ManuallyDrop`, `Arc::from_raw`, and cloned-but-forgotten arcs must remain balanced. Concurrent insertion/drop relies on shard locks and exact refcount checks.

## Test/Build Signals
The local smoke test validates map prefill, runtime insertion deduplication, clone/drop behavior, formatting, and cleanup back to the base map size. Compile-time layout assertions are also important build signals.
