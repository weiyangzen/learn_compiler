# Research: sources/rust/compiler/rustc_middle/src/mir/interpret/mod.rs

## Purpose

`mod.rs` is the public facade and allocation registry for the MIR interpreter subsystem used by CTFE and Miri. It wires together allocation, pointer, query, value, and error modules; defines global allocation identifiers; manages the `TyCtxt` allocation map; and provides target-endian integer byte helpers.

## Important APIs and Data Structures

- `GlobalId<'tcx>` identifies a constant, static, or promoted body through an `Instance` plus optional `Promoted` index.
- `AllocId` is the nonzero global allocation key used in constants and interpreter memory.
- `GlobalAlloc<'tcx>` classifies allocation IDs as function pointers, vtables, statics, memory, or synthetic `TypeId` storage.
- `AllocMap<'tcx>` stores `AllocId -> GlobalAlloc` mappings, a deduplication map, and the next allocation counter.
- `AllocDecodingState` and `AllocDecodingSession` decode serialized allocation IDs with per-entry locking and memoization.
- `specialized_encode_alloc_id`, `write_target_uint`, and `read_target_uint` are the main free functions.
- `TyCtxt` extension methods reserve, deduplicate, set, and retrieve allocation IDs.

## Control Flow

Encoding an `AllocId` asks `tcx.global_alloc` for the backing `GlobalAlloc`, writes an `AllocDiscriminant`, and then serializes the discriminant-specific payload. Decoding first reads the encoded allocation index and discriminant, locks that entry's decoding state, returns an already-decoded ID if present, or decodes and reserves the appropriate allocation in the interner before marking it done.

Allocation creation flows through `TyCtxt`: callers either reserve an empty ID and later freeze it with `set_alloc_id_memory` or `set_nested_alloc_id_static`, or use deduplicating helpers for immutable memory, statics, functions, vtables, and type IDs. `GlobalAlloc::mutability`, `size_and_align`, and unwrap helpers provide the interpreter and pretty-printer with allocation metadata.

## Dependencies

This file depends on `rustc_abi` for layout, endianness, address space, size, and alignment; `rustc_data_structures` for `ShardedHashMap`, `Lock`, `AtomicU64`, and `FxHashMap`; `rustc_hir` for static classification; serialization traits; tracing; and `crate::ty` for instances, layouts, typing environments, and printing. It re-exports types from `allocation`, `error`, `pointer`, and `value`.

## Integration Points

The module is exposed as `crate::mir::interpret` and is imported by MIR constants, pretty-printing, query code, and interpreter consumers. `pretty.rs` uses `GlobalAlloc`, `AllocId`, allocation rendering, and endian readers. `pointer.rs` and `value.rs` use `AllocId` and provenance definitions. Const-eval query methods in `queries.rs` produce results using the re-exported error aliases.

## Risks

Allocation IDs are global compiler-session state; reserving an ID without setting it before returning from a query can leave dangling IDs in constants. Deduplication must not be used for mutable memory because address identity matters. Lock ordering between `dedup` and `to_alloc` is documented to avoid deadlocks. Static size/alignment handling intentionally avoids evaluating some statics to prevent cycles, so changing it can reintroduce query cycles.

## Test and Build Signals

Build signals include rustc successfully compiling with incremental serialization and CTFE. Runtime signals include stable constant allocation decoding across threads, no ICEs from dangling `AllocId`s in constants, correct deduplication of immutable function/vtable/type IDs, and correct endian round trips for target integers on little- and big-endian targets.
