# Research: sources/mold/third-party/zstd/tests/cli-tests/compression/multiple-files.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/compression/multiple-files.sh`
Purpose: validates mixed multi-file and stdin handling for compression/decompression. Key cases: file/stdin mixtures, `-d` with multiple compressed inputs, and `-c` output aggregation. Dependencies: shell, `zstd`, `cat`. Integration: targets filename-table handling and `stdinmark` logic in CLI/file I/O. Risks/study notes: output checks are manual/implicit via command success and printed contents.
