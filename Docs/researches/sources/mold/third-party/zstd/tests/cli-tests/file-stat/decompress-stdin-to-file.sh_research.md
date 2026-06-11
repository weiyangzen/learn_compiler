# Research: sources/mold/third-party/zstd/tests/cli-tests/file-stat/decompress-stdin-to-file.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/file-stat/decompress-stdin-to-file.sh`
Purpose: tests stat tracing for stdin-to-file decompression. Key cases: archive piped via stdin with `-o file`. Dependencies: `datagen`, shell. Integration: no-input-filename branch for decompression metadata handling. Risks/study notes: minimal correctness check.
