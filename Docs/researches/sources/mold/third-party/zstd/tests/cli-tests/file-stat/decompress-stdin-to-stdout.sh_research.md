# Research: sources/mold/third-party/zstd/tests/cli-tests/file-stat/decompress-stdin-to-stdout.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/file-stat/decompress-stdin-to-stdout.sh`
Purpose: tests stat tracing for stdin-to-stdout decompression. Key cases: `< file.zst > file` with `-dcq --trace-file-stat`. Dependencies: `datagen`, shell. Integration: pure stream decompression path. Risks/study notes: smoke only.
