# Research: sources/mold/third-party/zstd/contrib/pzstd/utils/ResourcePool.h

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/pzstd/utils/ResourcePool.h`
- Purpose: reusable thread-safe pool for mutable resources like zstd stream contexts.
- Important symbols/deps: templated `ResourcePool<T>`, `Factory`, `Free`, `UniquePtr`, and returning resources via custom deleter.
- Risks/study notes: pool lifetime must exceed all checked-out resources, enforced only by convention plus `assert(inUse_ == 0)` in the destructor. It recycles objects without resetting them, so callers must reinitialize before reuse.
