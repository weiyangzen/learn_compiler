# Research: sources/rust/src/etc/gdb_providers.py

## Purpose

This module implements the Rust standard library pretty-printer providers used by GDB. Each provider knows how to read a specific Rust value layout from debug information and expose a readable summary, children, child count, and display hint to GDB.

## Important APIs/Data Structures

- `unwrap_unique_or_non_null()` extracts raw pointers through historical `Unique` and `NonNull` wrapper layouts.
- `unwrap_scalar_wrappers()` unwraps nested scalar wrapper structs used around borrow counts and atomic values.
- `printer_base` is `gdb.ValuePrinter` on newer GDBs and `object` otherwise.
- `EnumProvider` prints older Rust enum layouts.
- String providers: `StdStringProvider`, `StdOsStringProvider`, and `StdStrProvider`.
- Sequence providers: `StdSliceProvider`, `StdVecProvider`, and `StdVecDequeProvider`.
- Smart pointer and interior mutability providers: `StdRcProvider`, `StdCellProvider`, `StdRefProvider`, and `StdRefCellProvider`.
- Numeric wrapper provider: `StdNonZeroNumberProvider`.
- Tree map helpers and providers: `children_of_btree_map()`, `StdBTreeSetProvider`, and `StdBTreeMapProvider`.
- Hash table providers: `StdOldHashMapProvider` for older pre-hashbrown layout and `StdHashMapProvider` for newer hashbrown-backed maps and sets.
- Constants `ZERO_FIELD = "__0"` and `FIRST_FIELD = "__1"` access tuple-like fields in Rust debug info.

## Control Flow

Providers are instantiated with a `gdb.Value`. Constructors extract the relevant fields and cache lengths, pointers, counts, or layout flags. GDB later calls `to_string()`, `children()`, `num_children()`, and `display_hint()` as available.

Array-like providers compute data pointers and yield indexed children through `_enumerate_array_elements`, which catches inaccessible memory and yields an `"inaccessible"` sentinel before stopping. `StdVecDequeProvider` accounts for ring-buffer head, length, and capacity. `StdRcProvider` and `StdRefCellProvider` unwrap counters and expose both the payload and borrow/reference counts.

`children_of_btree_map` recursively walks BTree nodes in key order. It handles historical boxed node and optional-root layouts, casts leaf nodes to internal nodes when height is greater than zero, and handles zero-sized keys or values by producing `()`.

Hash map providers scan control or hash metadata to collect occupied bucket indices. The newer hashbrown provider supports both old and new table data placement, while the old provider reconstructs pair offsets from hash-array sizing and alignment.

## Dependencies

- GDB Python API: `gdb.Value`, `gdb.Type`, pointer arithmetic, `lookup_type`, `parse_and_eval`, and lazy string support.
- Python `sys.version_info` compatibility handling for Python 2 and 3.
- Rust standard library internal layouts across many compiler versions.
- `gdb_lookup.py` selects these providers through Rust type classification.

## Integration Points

- Imported by `gdb_lookup.py` and never registered directly by this file.
- Forms the rendering layer for Rust values in GDB.
- Compatibility comments reference specific Rust versions where layout changes occurred, making this file a maintenance map for debugger support across old and current artifacts.

## Risks

- The code depends on private Rust implementation details, including field names such as `vec`, `buf`, `inner`, `ptr`, `len`, `table`, `ctrl`, `bucket_mask`, `root`, and `height`.
- Debug info omissions, optimized builds, or layout changes can raise GDB exceptions during provider construction or child iteration.
- Hash table scanning assumes the table's item count matches the number of occupied control bytes; corrupted or partially initialized values could cause indexing errors.
- BTree traversal uses string-based type-name rewriting from `LeafNode` to `InternalNode`, which is fragile across naming changes.
- Python 2 compatibility branches increase maintenance surface even though modern environments are likely Python 3.

## Test/Build Signals

- There is no standalone unit test in this file.
- Effective validation requires GDB sessions against Rust programs containing all supported standard library types.
- Strong test coverage should include empty and nonempty strings, slices, `Vec`, wrapped `VecDeque`, `Rc`, `Arc`, `Cell`, `RefCell`, `BTreeMap`, `BTreeSet`, `HashMap`, `HashSet`, zero-sized keys/values, and older layout artifacts when compatibility is claimed.
- Failure signals are debugger exceptions, wrong child counts, incorrect display hints, or values printed with raw implementation fields instead of provider summaries.
