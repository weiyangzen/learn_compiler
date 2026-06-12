# Research: sources/rust/compiler/rustc_middle/src/mir/interpret/allocation/provenance_map.rs

## Purpose
This file stores and manipulates pointer provenance for allocation bytes, optimizing for whole pointer-sized provenance while supporting byte fragments for partial pointer operations.

## Important APIs/Data Structures
`PointerFrag<Prov>` records one byte fragment of a pointer, including fragment index, provenance, and raw pointer bytes. `ProvenanceMap<Prov>` stores whole-pointer provenance in `SortedMap<Size, Prov>` and optional byte fragments in a boxed sorted map. `ProvenanceCopy<Prov>` owns relative whole-pointer and byte-fragment lists prepared for repeated copies.

## Control Flow
Whole-pointer ranges are adjusted backward by `pointer_size - 1` to detect overlap. `get_range`, `range_empty`, and `provenances` expose provenance queries. `merge_bytes` attempts to rebuild whole pointers from adjacent fragments. `read_ptr` first checks exact whole-pointer provenance, then absence of provenance, then attempts to validate a full set of matching fragments while allowing wildcard fragments. `clear` removes provenance in a range, preserving overlapping pointer remainders as byte fragments. `write_wildcards` clears and writes wildcard byte fragments. `prepare_copy` collects fully contained whole pointers plus byte fragments and edge-overlapping pointer fragments relative to a copied range. `apply_copy` inserts repeated shifted copies.

## Dependencies
The module depends on `rustc_abi::{HasDataLayout, Size}`, `SortedMap`, rustc serialization/stable hashing, tracing, the parent `AllocRange` and `alloc_range`, and interpreter `AllocError`/`AllocResult`.

## Integration Points
`Allocation` delegates provenance reads, writes, clearing, wildcard native writes, merge attempts, and repeated-copy preparation/application to this map. Interned allocations expose only whole-pointer provenance through `ptrs()`.

## Risks
Partial pointer handling is correctness-critical. If fragments are merged incorrectly, invalid pointers can be reconstructed; if fragments are rejected too aggressively, valid bytewise copies fail. Encoding asserts byte fragments are absent, so interning must reject or merge partial provenance first. Offset-as-address provenance modes alter fallback behavior for partial pointers and pointer-as-int reads.

## Test/Build Signals
Interpreter and Miri tests for pointer reads, partial copies, wildcard native writes, provenance clearing, repeated memcpy, and interning allocations validate behavior. Serialization builds catch the invariant that byte fragments are not encoded.
