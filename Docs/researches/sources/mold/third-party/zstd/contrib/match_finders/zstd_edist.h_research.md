# Research: sources/mold/third-party/zstd/contrib/match_finders/zstd_edist.h

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/match_finders/zstd_edist.h`
- Purpose: public header for the experimental edit-distance sequence generator, with substantial rationale about patching/similar-file use cases.
- Important symbols/deps: exposes only `ZSTD_eDist_genSequences()` and includes `zstd_internal.h` for `ZSTD_Sequence`.
- Risks/study notes: the header is explicit that this contrib path is exploratory and generally worse than normal zstd for large similar files. It is useful mainly as algorithm documentation and an alternate sequence source, not as a mature fast path.
