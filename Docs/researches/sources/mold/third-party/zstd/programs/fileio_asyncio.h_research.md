# Research: sources/mold/third-party/zstd/programs/fileio_asyncio.h

Source group: `group-007448-65a0c6593dba`
Grouped report: `Docs/researches/groups/group-007448-65a0c6593dba_research.md`

## `sources/mold/third-party/zstd/programs/fileio_asyncio.h`
- Purpose: declares async IO pool data structures and APIs.
- Important symbols/configuration: `MAX_IO_JOBS` bounds queue depth; `IOPoolCtx_t` stores thread-pool state, shared available-job stack, mutex, active file, and job buffer sizing; `ReadPoolCtx_t` adds EOF tracking, ordered-completion bookkeeping, coalescing buffer, and completion condition variable; `WritePoolCtx_t` adds sparse-write skip state; `IOJob_t` is the per-buffer work unit.
- Dependencies: includes libzstd common threading/pool headers, platform helpers, and `fileio_types.h`.
- Integration role: defines the ABI between `fileio.c` and the async implementation.
- Risks: structs are public and mutable, but comments imply callers should treat most fields as internal; misuse could violate invariants around buffer ownership or job ordering.
- Study notes: the header documents the intended abstraction clearly: consumer code should use the accessor functions rather than manipulate pool internals directly.
