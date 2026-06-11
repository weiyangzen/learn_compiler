# Research: sources/mold/third-party/zstd/lib/common/error_private.c

Source group: `group-007435-b47df6c6fde3`
Grouped report: `Docs/researches/groups/group-007435-b47df6c6fde3_research.md`

## `sources/mold/third-party/zstd/lib/common/error_private.c`
- Purpose/role: embeds the canonical internal error-string table via `ERR_getErrorString()`, mapping `ZSTD_ErrorCode` values to human-readable text. `ZSTD_STRIP_ERROR_STRINGS` can collapse all messages to one stripped placeholder.
- Risks/study notes: this is the single binary source of strings, so it matters for binary size and diagnostics but not algorithmic behavior. The switch includes some “unstable” internal errors that may change across versions.
