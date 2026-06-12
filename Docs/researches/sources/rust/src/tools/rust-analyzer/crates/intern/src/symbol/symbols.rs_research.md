# Research: sources/rust/src/tools/rust-analyzer/crates/intern/src/symbol/symbols.rs

## Purpose
This generated-style module defines rust-analyzer's known static symbols and indexed symbol families. It lets common names, keywords, ABI strings, small integers, and generated names be represented without heap allocation or runtime map insertion.

## Important APIs and Data Structures
The `define_symbols!` macro creates static `Symbol` constants, alias constants with explicit string values, indexed list types such as `Integer` and `RaGeneratedName`, and a `prefill` function for the global symbol map. `Integer::as_uint` fast-paths static integer symbols back to numeric offsets and falls back to string parsing for runtime symbols.

## Control Flow
At compile time, the macro expands large lists of statically backed symbols. At runtime, `prefill` creates a DashMap and inserts list entries and named symbols into the correct shards using the same hasher as runtime interning. Indexed `get` methods return static symbols for covered indices and allocate runtime symbols for out-of-range indices.

## Dependencies
The file depends on `arrayvec::ArrayString` for bounded out-of-range indexed symbol construction, DashMap and `SharedValue` for prefill, `rustc_hash::FxHasher`, and the private `TaggedArcPtr` representation from `symbol.rs`.

## Integration Points
The parent `Symbol::intern` initializes its global map with `symbols::prefill`, so these constants are visible to runtime lookup and deduplication. The crate root re-exports this module as `intern::sym`, making symbols available across rust-analyzer.

## Risks
Static symbol equality relies on each string living in a stable static slot. The large macro invocation is easy to edit incorrectly, especially for aliases whose Rust identifier differs from the symbol text. Indexed lists must remain contiguous because the macro asserts coverage by constructing a fixed array from explicit indices.

## Test/Build Signals
There are no local tests in this file, but `symbol.rs` smoke tests exercise prefill and static/runtime coexistence. Build failures in macro expansion, missing symbols, or duplicate identifiers are immediate signals.
