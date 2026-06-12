# Research: sources/rust/compiler/rustc_data_structures/src/memmap.rs

## Purpose
This module wraps memory-mapped file support behind rustc-friendly `Mmap` and `MmapMut` types, with Vec-backed fallbacks for Miri and wasm.

## Important APIs/Data Structures
`Mmap` dereferences to `[u8]` and exposes unsafe `map(File)`. `MmapMut` supports anonymous mutable mappings through `map_anon`, `flush`, `make_read_only`, and mutable slice dereferencing. On normal targets these wrap `memmap2`; on Miri/wasm they wrap `Vec<u8>`.

## Control Flow
`Mmap::map` uses `map_copy_read_only` on normal targets to avoid observing later file changes through a shared mapping. Fallback mapping reads the whole file into a vector. Mutable maps can be flushed and converted into read-only maps on normal targets; fallback operations are no-op or vector moves.

## Dependencies
The module depends on `std::fs::File`, `std::io`, deref traits, and conditionally `memmap2`.

## Integration Points
`marker.rs` marks `Mmap` as dynamically send/sync. Consumers can treat mapped data uniformly as byte slices across native, Miri, and wasm environments.

## Risks
`Mmap::map` is unsafe because callers must ensure the file is not mutated or truncated while mapped. The fallback `MmapMut::map_anon` creates a `Vec::with_capacity(len)` without setting length, so behavior differs from a zero-filled mmap if code expects slice length immediately.

## Test/Build Signals
No local tests are present; platform-specific build configurations and callers exercise this abstraction.
