# Research: sources/mold/third-party/zstd/contrib/pzstd/utils/Portability.h

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/pzstd/utils/Portability.h`
- Purpose: tiny portability header clearing Windows `min`/`max` macros and including `<algorithm>`.
- Important symbols/deps: `#undef min` / `#undef max`.
- Risks/study notes: important for template code like `Range` that relies on `std::min`.
