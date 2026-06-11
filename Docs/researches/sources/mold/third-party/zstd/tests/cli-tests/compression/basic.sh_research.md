# Research: sources/mold/third-party/zstd/tests/cli-tests/compression/basic.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/compression/basic.sh`
Purpose: broad smoke test for core compression flows. Key cases: force/keep/check flags, `--`, output file naming, stdout compression, gzip symlink behavior, `--rm`. Dependencies: shell, `zstd`, optional gzip symlink, `println`. Integration: covers many default CLI branches in `zstdcli.c` and file I/O. Risks/study notes: breadth is good, but assertions are mostly “command succeeds and round-trips.”
