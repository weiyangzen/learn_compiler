# Research: sources/mold/third-party/zstd/tests/cli-tests/common/mtime.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/common/mtime.sh`
Purpose: shared helper to compare file modification times across platforms. Key config: chooses `stat -c %Y` vs BSD `stat -f %m`; exports `assertSameMTime()`. Dependencies: `platform.sh`, `stat`, `die`. Integration: supports file-stat preservation tests. Risks/study notes: platform branching is simple but assumes listed `stat` variants cover all runners.
