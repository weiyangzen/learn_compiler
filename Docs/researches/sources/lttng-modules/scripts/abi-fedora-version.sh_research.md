# Research: sources/lttng-modules/scripts/abi-fedora-version.sh

Source group: `group-007305-9be76163890a`
Grouped report: `Docs/researches/groups/group-007305-9be76163890a_research.md`

## `sources/lttng-modules/scripts/abi-fedora-version.sh`
Purpose: extracts Fedora kernel revision information from `UTS_RELEASE`. Important logic: reads `include/generated/utsrelease.h`, confirms `.fcN.` exists, then emits the numeric revision component after the `-` in `X.Y.Z-REV...`. Dependencies/integration: shell/sed helper likely consumed by make/version-detection logic. Risks/study notes: parses Fedora presence but does not emit Fedora release number itself; format drift in `UTS_RELEASE` yields `0`.
