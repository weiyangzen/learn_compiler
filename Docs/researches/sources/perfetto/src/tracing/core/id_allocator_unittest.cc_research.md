# Research: sources/perfetto/src/tracing/core/id_allocator_unittest.cc

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/tracing/core/id_allocator_unittest.cc`
- Purpose: validates uniqueness, exhaustion, wraparound reuse, boundary IDs, `uint8_t` corner cases, and multi-allocation rollback semantics.
- Important symbols: custom matcher `ElementsAreUnique`; tests `IdAllocation`, `IdAllocation_U8`, `IdAllocationMultiple`.
- Dependencies: gTest/gMock, STL sets/unordered sets.
- Integration role: documents allocator contract, especially reuse of freed IDs and failure returning zero/empty container.
- Risks surfaced: none beyond intended fatal-on-invalid-use not being directly exercised.
