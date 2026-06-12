# Research: sources/rust/compiler/rustc_middle/src/query/on_disk_cache.rs

## Purpose

This file implements the incremental-compilation on-disk cache interface for selected query results, query side effects, spans, hygiene data, source-file identities, symbols, type data, and interpreter allocations. It loads serialized data from a previous session and serializes current-session data for future reuse.

## Important APIs/data structures

- `OnDiskCache` owns the serialized mmap, source-file mappings, query-value and side-effect indexes, allocation decoding state, and hygiene indexes.
- `Footer` stores lookup tables written at the end of the cache file.
- `AbsoluteBytePos`, `SourceFileIndex`, and `EncodedSourceFileId` describe positions and stable source-file identities.
- `CacheDecoder<'a, 'tcx>` implements `TyDecoder`, `SpanDecoder`, and `BlobDecoder` for reading cached data in the current session.
- `CacheEncoder<'a, 'tcx>` implements `TyEncoder`, `SpanEncoder`, and `Encoder` for writing cached data.
- `encode_tagged`/`decode_tagged` wrap values with tags and byte-length checks.

## Control flow

`OnDiskCache::new` decodes the footer position from the final bytes, reads the footer, and initializes indexes. Query loading checks whether a serialized dep-node index has a value, then creates a `CacheDecoder` at the stored byte position and decodes the tagged value. Serialization builds source-file indexes, encodes all selected query values through `tcx.encode_query_values`, encodes side effects, serializes reachable interpreter allocations, encodes hygiene data, writes a footer, then appends the footer position as the final fixed-size integer.

## Dependencies

This module depends on rustc serialization primitives, mmap support, stable crate/source identifiers, dep-graph indices, `QuerySideEffect`, type encoding/decoding traits, span and hygiene encoding, interpreter allocation decoding, HIR definition IDs, MIR, mono items, and `TyCtxt`.

## Integration points

`QuerySystem` stores an optional `OnDiskCache` for incremental mode. Generated query implementations use `try_load_query_value` for `cache_on_disk` queries. The dep graph uses `loadable_from_disk` and side-effect loading when marking nodes green. `queries.rs` modifiers decide which query values are encoded by `tcx.encode_query_values`.

## Risks

Cache format changes must preserve tag and footer consistency or invalidate old data safely. Span decoding relies on stable source-file IDs and correct foreign source-file import. `DefId` decoding assumes green inputs guarantee the def-path hash still resolves. Bugs in symbol offsets, allocation indexing, or hygiene hash mapping can corrupt reused incremental results.

## Test/build signals

Incremental compilation tests are the main signal: clean rebuilds, green-node reuse, macro hygiene reuse, cached spans, and side-effect replay. Serialization/deserialization panics from tag or byte-length mismatches indicate format or index errors. Non-incremental builds exercise little of this module.
