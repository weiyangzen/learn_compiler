# Research: sources/mold/third-party/zstd/tests/cli-tests/file-stat/compress-stdin-to-file.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/file-stat/compress-stdin-to-file.sh`
Purpose: tests stat tracing for stdin-to-file compression. Key cases: redirected stdin plus `-o file.zst`. Dependencies: `datagen`, shell. Integration: covers no-source-filename path with destination metadata handling. Risks/study notes: minimal assertion surface.
