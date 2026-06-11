# Research: sources/mold/third-party/zstd/tests/cli-tests/common/permissions.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/common/permissions.sh`
Purpose: shared helper to assert file permissions. Key config: GNU/BSD `stat` format selection and helpers `assertFilePermissions()`/`assertSamePermissions()`. Dependencies: `platform.sh`, `stat`, `die`. Integration: supports metadata-preservation tests around `UTIL_fchmod()`/`UTIL_setFDStat()`. Risks/study notes: compares numeric modes only, not owners/groups.
