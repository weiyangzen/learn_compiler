# Research: sources/mold/third-party/zstd/lib/common/xxhash.c

Source group: `group-007435-b47df6c6fde3`
Grouped report: `Docs/researches/groups/group-007435-b47df6c6fde3_research.md`

## `sources/mold/third-party/zstd/lib/common/xxhash.c`
- Purpose/role: thin instantiation TU for xxHash by defining `XXH_STATIC_LINKING_ONLY` and `XXH_IMPLEMENTATION` before including `xxhash.h`. It exists to emit the actual xxHash function bodies once.
- Risks/study notes: all meaningful logic is in `xxhash.h`, not here. From a build/integration perspective this file is the anchor that turns header-provided implementation into linked objects.
