# Research: sources/perfetto/src/tracing/core/shared_memory_abi_unittest.cc

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/tracing/core/shared_memory_abi_unittest.cc`
- Purpose: exhaustive state-machine tests for page partitioning, chunk acquisition/release, header propagation, flag manipulation, and shmem-emulation behavior across multiple page sizes.
- Important symbols: parameterized `SharedMemoryABITest`; tests `NominalCases` and `ShmemEmulation`.
- Dependencies: aligned test buffer harness, public shared memory ABI types.
- Integration role: executable specification for chunk/page lifecycle invariants and layout math.
- Risks surfaced: tests reflect strong assumptions about page layouts and chunk counts; any ABI bitfield changes would require broad updates.
