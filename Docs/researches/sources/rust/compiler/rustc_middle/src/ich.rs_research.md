# Research: sources/rust/compiler/rustc_middle/src/ich.rs

## Purpose

This file defines `StableHashState`, the incremental compilation hashing context used by rustc middle-layer code. It provides stable hashing of spans, def IDs, and related compiler data in a way that survives session-local address and ID changes.

The key responsibility is converting unstable runtime references, especially spans and def IDs, into stable identifiers suitable for incremental reuse decisions.

## Important APIs and Data Structures

- `CachingSourceMap<'a>`: lazily wraps a `SourceMap` in `CachingSourceMapView` only when span hashing needs line/column data.
- `StableHashState<'a>`: holds untracked compiler data, the `-Z incremental-ignore-spans` value, the lazy source-map view, and `StableHashControls`.
- `StableHashState::new`: initializes default span-hashing controls from session options.
- `StableHashState::while_hashing_spans`: temporarily changes whether spans are hashed.
- `StableHashState::stable_hash_controls`: exposes current controls.
- `StableHashCtxt` implementation:
  - `stable_hash_span`
  - `def_path_hash`
  - `assert_default_stable_hash_controls`
  - `stable_hash_controls`

## Control Flow

When stable hashing a structure, rustc passes a mutable `StableHashState`. If a span is encountered and span hashing is enabled, `stable_hash_span` hashes syntax context and parent first. Dummy or unmappable spans get invalid tags. Spans enclosed by a parent definition span are hashed relative to that parent. Otherwise, the source map is lazily converted to a caching view, line/column information is computed, and the hash includes the stable file ID, packed start/end line-column data, and byte length.

For def IDs, `def_path_hash` distinguishes local and foreign definitions, reading local definitions or crate store data from `Untracked`. `assert_default_stable_hash_controls` enforces that metadata-sensitive hashes do not run under non-default span hashing controls.

## Dependencies

The file depends on stable hashing traits and raw types, `Session`, `Untracked`, `SourceMap`, `CachingSourceMapView`, span primitives, `DefId`, `LocalDefId`, `DUMMY_SP`, and standard hashing.

## Integration Points

`TyCtxt::with_stable_hashing_context` constructs or uses this state for query result hashing, HIR hashing, dep node key hashing, crate hashes, and incremental verification. The comment notes that changes to span hashing must be reflected in `SpanEncoder` implementations, tying this file to metadata/on-disk encoding consistency.

## Risks

Span hashing is subtle. Hashing raw byte positions would be unstable, but insufficient line/column or length data can incorrectly reuse query results. The relative-span optimization depends on correct parent spans from `untracked.source_span`. Disabling span hashing must obey `incremental_ignore_spans`; otherwise metadata hashes may be built with controls that do not match session defaults. Foreign/local def path hashing must remain stable across sessions and crate store changes.

## Test and Build Signals

Incremental compilation tests, `-Z incremental-verify-ich`, span-sensitive UI tests, and reproducible build scenarios are key signals. Tests involving source edits that move files, change line endings, alter macro contexts, or modify parent definition spans are especially relevant.
