# Research: sources/mold/third-party/zstd/tests/cli-tests/common/platform.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/common/platform.sh`
Purpose: test-suite platform normalization shell script. Key config: derives `UNAME`, `INTOVOID`, `DEVDEVICE`, platform MD5 command, `DIFF`, and runtime `hasMT` by probing `zstd -T2`. Dependencies: shell environment, `uname`, `zstd`, `grep`. Integration: sourced by many CLI tests for OS-specific command differences. Risks/study notes: runtime probing via stderr text is brittle if messages change.
