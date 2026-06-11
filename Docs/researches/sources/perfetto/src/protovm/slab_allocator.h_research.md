# Research: sources/perfetto/src/protovm/slab_allocator.h

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protovm/slab_allocator.h`
- Purpose: generic slab allocator tuned for many fixed-size allocations with O(1) free-list access and slab lookup by 4KB block.
- Key symbols: `Slab<ElementSize, ElementAlign, Blocks4KB>` manages slots inside paged memory; `SlabAllocator` manages full/non-full intrusive lists and `block_4KB_aligned_to_slab_` hash map.
- Dependencies/integration: uses Perfetto paged memory, intrusive lists, flat hash map; relevant for allocator-backed ProtoVM memory management even though actual `Allocator` implementation is not shown here.
- Risks/study notes: compile-time capacity assumptions require at least 128 elements per slab; alignment above 4KB is unsupported; empty slabs are not always freed to avoid allocation thrash.
