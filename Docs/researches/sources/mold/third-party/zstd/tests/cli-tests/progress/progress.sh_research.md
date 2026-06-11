# Research: sources/mold/third-party/zstd/tests/cli-tests/progress/progress.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/progress/progress.sh`
Purpose: companion smoke test for cases where progress output should be enabled. Key config: combinations of `--progress`, fake stderr console, and quiet mode across many I/O shapes. Dependencies: `platform.sh`, shell, `zstd`. Integration: exercises explicit/implicit progress enabling paths. Risks/study notes: like `no-progress.sh`, it does not inspect emitted progress text directly, so coverage is behavioral but shallow.
