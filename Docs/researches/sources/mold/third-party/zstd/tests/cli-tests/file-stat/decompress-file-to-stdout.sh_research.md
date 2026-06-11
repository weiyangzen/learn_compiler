# Research: sources/mold/third-party/zstd/tests/cli-tests/file-stat/decompress-file-to-stdout.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/file-stat/decompress-file-to-stdout.sh`
Purpose: tests stat tracing when decompressing a file to stdout. Key cases: `zstd -dcq --trace-file-stat file.zst > file`. Dependencies: `datagen`, shell. Integration: stream-output stat tracing path. Risks/study notes: smoke only.
