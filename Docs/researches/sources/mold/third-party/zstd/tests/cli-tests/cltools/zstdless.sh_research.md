# Research: sources/mold/third-party/zstd/tests/cli-tests/cltools/zstdless.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/cltools/zstdless.sh`
Purpose: smoke test wrapper tool `zstdless`. Key cases: normal file, pass-through of `less` flags, bad path. Dependencies: shell harness, `zstdless`, and likely `less`. Integration: validates argument forwarding and decompression wrapper availability. Risks/study notes: interactive pager behavior can be environment-sensitive.
