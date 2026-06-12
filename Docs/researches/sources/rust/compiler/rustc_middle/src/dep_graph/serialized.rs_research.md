# Research: sources/rust/compiler/rustc_middle/src/dep_graph/serialized.rs

## Purpose

This file defines the serialized dependency graph format and the encoder/decoder that bridge on-disk incremental data with the current session. It is optimized for low memory overhead and fast fixed-size reads: node headers pack dep kind, index, key fingerprint, value fingerprint, edge width, and often edge count; edge lists are stored in a compact byte-width-per-node encoding.

## Important APIs and Data Structures

- `SerializedDepNodeIndex`: previous-session graph index with upper bits reserved for hybrid index encodings.
- `SerializedDepGraph`: decoded previous graph containing nodes, value fingerprints, edge headers, packed edge data, reverse index maps, and session count.
- `SerializedDepGraph::decode`: manual decoder for the on-disk graph.
- `SerializedDepGraph::edge_targets_from`, `index_to_node`, `node_to_index_opt`, `value_fingerprint_for_index`, `node_count`, and `session_count`.
- `EdgeHeader`: packed start offset and bytes-per-index for a node's outgoing edge list.
- `SerializedNodeHeader`: 38-byte packed fixed header for each node.
- `NodeInfo`: in-memory current-node payload used for encoding new or re-executed nodes.
- `GraphEncoder`: public encoder wrapper used by `CurrentDepGraph`.
- `EncoderState` and `LocalEncoderState`: shared and worker-local streaming encoder state.

## Control Flow

Decoding starts from a `MemDecoder`. The decoder reads fixed-size counts from the end of the file, preallocates arrays, then iterates over encoded nodes. Each `SerializedNodeHeader` reconstructs the node, value fingerprint, serialized index, edge byte width, and either inline or separately encoded edge count. Edge bytes are copied into a flattened array with padding so later fixed-size reads can safely mask unused bytes. After node data, dep-kind counts and the session count are read, and reverse lookup maps are built by dep kind and key fingerprint.

Encoding is demand-driven. `GraphEncoder::send_new` encodes a brand-new node. `send_and_color` encodes a re-executed previous node and atomically colors it red or green. `send_promoted` encodes a previous node directly from the previous graph after its dependencies have already been assigned current indices. Worker threads reserve `DepNodeIndex` values in batches of 256, write to thread-local `MemEncoder`s, and flush chunks to the shared file. `finish` broadcasts final flushes, writes dep-kind counts, increments session count, appends node/edge totals at the file end, records profiling size, and optionally prints incremental statistics.

## Dependencies

The file depends on dep graph core types, `EdgesVec`, `RetainedDepGraph`, `DepNodeColorMap`, `FileEncoder`, `MemEncoder`, `MemDecoder`, serialization traits, stable fingerprints, worker-local storage, atomics, locks, profiling, and session options.

## Integration Points

`graph.rs` calls `GraphEncoder` through `CurrentDepGraph` to write the graph while queries execute. `SerializedDepGraph` is the previous-session input for red-green marking. Optional retained graph support feeds `RetainedDepGraph`. Incremental statistics and artifact size reporting connect to session profiling and `-Zincremental-info`.

## Risks

This file has tight binary layout invariants. Header bit allocation depends on `DepKind::MAX`, `SerializedDepNodeIndex` size, and bytes-per-index encoding. Edge data padding is required for fixed-size masked reads. Duplicate dep nodes are rejected except `Null` and `SideEffect`. Thread-local index reservation can leave unused `Null` slots, so decoding must tolerate node maxima larger than actual node counts. Color races must be handled consistently between `send_and_color` and `send_promoted`.

## Test and Build Signals

Incremental compile/recompile tests validate graph round-tripping and green promotion. `-Z incremental-verify-ich` helps detect incorrect value fingerprint reuse. Debug assertions in `SerializedNodeHeader::new` validate header round-trips. Large crates exercise edge-width selection, spilled edge counts, worker-local flushing, and sparse node indices.
