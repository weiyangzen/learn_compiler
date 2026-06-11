# Research: sources/mold/third-party/zstd/tests/cli-tests/progress/no-progress.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/progress/no-progress.sh`
Purpose: verifies situations where progress output should stay hidden. Key config: sources `platform.sh`, iterates many argument combinations involving fake-console flags, quiet modes, and `--no-progress` across file/pipe/multi-file operations. Dependencies: shell harness, `zstd`. Integration: covers `UTIL_isConsole()` faking plus `FIO_setProgressSetting()` decision logic. Risks/study notes: script does not grep stderr, so it mainly ensures commands succeed under those flag combinations rather than asserting absence of text.
