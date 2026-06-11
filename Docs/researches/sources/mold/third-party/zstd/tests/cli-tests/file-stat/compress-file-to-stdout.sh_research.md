# Research: sources/mold/third-party/zstd/tests/cli-tests/file-stat/compress-file-to-stdout.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/file-stat/compress-file-to-stdout.sh`
Purpose: tests stat tracing when compressing a file to stdout. Key cases: `zstd file -cq --trace-file-stat > file.zst`. Dependencies: `datagen`, shell. Integration: ensures trace/stat path works without destination file metadata updates. Risks/study notes: simple smoke coverage only.
