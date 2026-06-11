# Research: sources/mold/third-party/zstd/contrib/linux-kernel/zstd_compress_module.c

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/linux-kernel/zstd_compress_module.c`
- Purpose: kernel-facing compression shim translating the older Linux zstd API into current upstream `ZSTD_*` APIs and exporting the result as a module.
- Important symbols/deps: `zstd_cctx_init()` maps `zstd_parameters` into `ZSTD_CCtx_setParameter()` calls; exports clevel helpers, workspace estimators, static-context initializers, stream APIs, and external-sequence-producer helpers. Uses `common/zstd_internal.h`, `common/zstd_deps.h`, and `compress/zstd_compress_internal.h`.
- Risks/study notes: `pledged_src_size == 0` is translated to `ZSTD_CONTENTSIZE_UNKNOWN`, preserving legacy Linux semantics. Workspace estimation for external sequence producers is synthetic via `dummy_external_sequence_producer()`, so users must understand it is capacity planning only, not functional production logic.
