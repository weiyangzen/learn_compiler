# Research: sources/perfetto/src/protovm/allocator.cc

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/protovm/allocator.cc`
Implements memory-accounted allocation for mutable proto VM nodes. `Allocator` enforces a hard byte budget across slab-allocated `Node`/`MapNode` objects and heap-copied byte blobs, with recursive deletion routines that walk `Node::Message`, repeated-field map structures, and `Node::Bytes`. Error handling uses `PROTOVM_ABORT`/`PROTOVM_RETURN`, so allocation failure is reported as `StatusOr` rather than silent nulls. Main risks are manual recursive ownership logic, dependence on `Node` variant layout, and the need to keep `used_memory_bytes_` perfectly balanced across all paths.
