# Research: sources/mold/third-party/zstd/tests/cli-tests/common/format.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/common/format.sh`
Purpose: shared shell helpers for format-related tests. Key functions: `zstd_supports_format()` checks `zstd -h` output, `format_extension()` maps CLI format names to filename extensions. Dependencies: `platform.sh`, `grep`. Integration: reduces duplication across compression format tests. Risks/study notes: help-text parsing couples tests to presentation strings.
