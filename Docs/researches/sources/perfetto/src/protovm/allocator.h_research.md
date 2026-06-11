# Research: sources/perfetto/src/protovm/allocator.h

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/protovm/allocator.h`
Declares the allocator API and documents its role as centralized memory governor for `RwProto`. The templated `CreateNode<T>` constructs variant payloads in slab memory; `CreateMapNode` handles keyed ownership pairs; deletion APIs explicitly distinguish deleting a node from deleting only referenced payloads. Important constants are `kNodeSize` and `kNodeAlign`, derived from the larger/aligned of `Node` and `MapNode`. Study note: ownership is expressed through `OwnedPtr`, so correct use depends on the custom pointer semantics from unseen files.
