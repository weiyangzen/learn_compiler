# Research: sources/mold/third-party/zstd/contrib/pzstd/utils/Likely.h

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/pzstd/utils/Likely.h`
- Purpose: branch prediction hint macros.
- Important symbols/deps: `LIKELY(x)` / `UNLIKELY(x)` map to `__builtin_expect` on GCC >= 4, otherwise identity.
- Risks/study notes: trivial helper, used mainly in `Range` bounds checks.
