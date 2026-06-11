# Research: sources/perfetto/src/trace_processor/util/bump_allocator.h

Source group: `group-007539-0e5f5706524d`
Grouped report: `Docs/researches/groups/group-007539-0e5f5706524d_research.md`

## `sources/perfetto/src/trace_processor/util/bump_allocator.h`
- Purpose: public API and invariants for the bump allocator.
- Important symbols: constants `kChunkSize`, `kAllocLimit`, bit layout of `AllocId`, `Alloc/Free/GetPointer/EraseFrontFreeChunks/PastTheEndId`.
- Dependencies/integration: depends on `CircularQueue`, alignment helpers, and logging.
- Risks/study notes: serialized `AllocId` encoding is ABI-relevant inside the component; comments stress total 4GB limit, non-idempotent `Free`, and strict alignment/size preconditions.
