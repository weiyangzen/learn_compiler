# Research: sources/mold/third-party/zstd/contrib/linux-kernel/zstd_decompress_module.c

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/linux-kernel/zstd_decompress_module.c`
- Purpose: kernel-facing decompression/error wrapper module exporting static-context and streaming decompression entrypoints.
- Important symbols/deps: wraps `ZSTD_isError`, `ZSTD_getErrorCode`, `ZSTD_getErrorName`, DCtx/DStream workspace estimators and initializers, streaming decode, and frame header/size helpers. Depends on `<linux/zstd.h>` plus `common/zstd_deps.h`.
- Risks/study notes: `zstd_init_dstream()` ignores `max_window_size` at init time and relies on the caller having sized the workspace correctly via `zstd_dstream_workspace_bound()`. This preserves the old API shape but hides the fact that the runtime initializer itself does not enforce the limit.
