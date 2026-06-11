# Research: sources/lttng-modules/scripts/abi-debian-version.sh

Source group: `group-007305-9be76163890a`
Grouped report: `Docs/researches/groups/group-007305-9be76163890a_research.md`

## `sources/lttng-modules/scripts/abi-debian-version.sh`
Purpose: derives a numeric Debian kernel ABI version from generated kernel headers. Important logic: reads `include/generated/package.h`, extracts `LINUX_PACKAGE_ID`, strips backport suffixes, parses base revision and security update, then emits `base*100 + security`. Dependencies/integration: pure shell/sed helper for build/version conditionals against Debian-flavored kernels. Risks/study notes: tightly coupled to Debian header string formats; missing header or unexpected package naming collapses to `0`.
