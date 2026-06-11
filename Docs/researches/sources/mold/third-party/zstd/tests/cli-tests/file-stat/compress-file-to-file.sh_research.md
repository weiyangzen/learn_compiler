# Research: sources/mold/third-party/zstd/tests/cli-tests/file-stat/compress-file-to-file.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/file-stat/compress-file-to-file.sh`
Purpose: tests file-stat tracing during file-to-file compression with preset source permissions. Key cases: source `chmod 642`, compress with `--trace-file-stat`, test output. Dependencies: `datagen`, shell. Integration: covers file metadata observation/copying paths. Risks/study notes: does not assert final permission values directly.
