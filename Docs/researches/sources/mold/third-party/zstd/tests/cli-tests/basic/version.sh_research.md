# Research: sources/mold/third-party/zstd/tests/cli-tests/basic/version.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/basic/version.sh`
Purpose: version flag smoke test. Key cases: `-V` and `--version`. Dependencies: shell and `zstd`. Integration: verifies `printVersion()` early-exit path. Risks/study notes: no assertions on verbose/default formatting.
