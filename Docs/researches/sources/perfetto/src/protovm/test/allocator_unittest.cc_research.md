# Research: sources/perfetto/src/protovm/test/allocator_unittest.cc

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protovm/test/allocator_unittest.cc`
- Purpose: validates allocator memory-limit enforcement and deallocation accounting.
- Key symbols: `AllocatorTest::TestAllocationRespectsMemoryLimit` exercises node/map-node allocation failure and reuse; byte allocation test checks `DeleteReferencedData`.
- Dependencies/integration: depends on unseen `Allocator` API plus `OwnedPtr<Node>`/`MapNode`.
- Risks/study notes: tests encode an important capacity fact: a `MapNode` allocation effectively consumes room for both map node and nested node, halving expected allocations relative to plain node allocation.
