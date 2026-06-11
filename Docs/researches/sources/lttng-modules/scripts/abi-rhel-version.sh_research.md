# Research: sources/lttng-modules/scripts/abi-rhel-version.sh

Source group: `group-007305-9be76163890a`
Grouped report: `Docs/researches/groups/group-007305-9be76163890a_research.md`

## `sources/lttng-modules/scripts/abi-rhel-version.sh`
Purpose: converts `RHEL_RELEASE` into a sortable numeric ABI token. Important logic: reads `include/generated/uapi/linux/version.h`, parses major/minor/patch, emits `major*10000 + minor*100 + patch`. Dependencies/integration: simple shell helper for RHEL kernel feature/version matching. Risks/study notes: assumes `RHEL_RELEASE` macro exists and stays in `a.b.c` format.
