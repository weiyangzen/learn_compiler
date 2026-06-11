# Research: sources/mold/third-party/zstd/examples/common.h

Source group: `group-007435-b47df6c6fde3`
Grouped report: `Docs/researches/groups/group-007435-b47df6c6fde3_research.md`

## `sources/mold/third-party/zstd/examples/common.h`
- Purpose/role: header-only utility layer for the example programs; wraps file sizing, file I/O, allocation, and zstd error checking in `*_orDie()` helpers plus `CHECK` / `CHECK_ZSTD`. Important symbols are `COMMON_ErrorCode`, `HEADER_FUNCTION`, `fsize_orDie()`, `mallocAndLoadFile_orDie()`, and `saveFile_orDie()`. Depends on libc file APIs, `stat(2)`, and public zstd API for `ZSTD_isError()` / `ZSTD_getErrorName()`.
- Risks/study notes: all helpers terminate the process on failure, so examples are intentionally non-library-grade. `loadFile_orDie()` and `fsize_orDie()` reject files that cannot round-trip from `off_t` to `size_t`, which is a useful large-file guard but means no graceful handling path exists.
