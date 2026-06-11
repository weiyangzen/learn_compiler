# Research: sources/lttng-modules/scripts/abi-sle-version.sh

Source group: `group-007305-9be76163890a`
Grouped report: `Docs/researches/groups/group-007305-9be76163890a_research.md`

## `sources/lttng-modules/scripts/abi-sle-version.sh`
Purpose: identifies SUSE kernel builds and extracts SLE release triplet values. Important logic: checks `CONFIG_SUSE_KERNEL` in `autoconf.h`, then parses the middle `UTS_RELEASE` component and prints `major minor patch`, defaulting omitted minor/patch to `0`. Dependencies/integration: shell parser for SLE-specific compatibility handling. Risks/study notes: output format differs from the other ABI scripts because it emits three space-separated fields, so callers must expect that shape.
