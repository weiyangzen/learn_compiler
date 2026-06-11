# Research: sources/mold/third-party/zstd/tests/cli-tests/file-stat/decompress-file-to-file.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/file-stat/decompress-file-to-file.sh`
Purpose: tests stat tracing on file-to-file decompression. Key cases: create archive, set archive permissions, decompress with `--trace-file-stat`. Dependencies: `datagen`, shell. Integration: relevant to `UTIL_setFDStat()`/permission restoration code paths. Risks/study notes: again, no explicit permission/mtime assertions here.
