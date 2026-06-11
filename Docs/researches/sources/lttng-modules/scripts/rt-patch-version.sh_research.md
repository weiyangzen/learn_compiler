# Research: sources/lttng-modules/scripts/rt-patch-version.sh

Source group: `group-007305-9be76163890a`
Grouped report: `Docs/researches/groups/group-007305-9be76163890a_research.md`

## `sources/lttng-modules/scripts/rt-patch-version.sh`
Purpose: extracts PREEMPT_RT patch level from kernel source/header trees. Important logic: looks for `localversion-rt` in two locations, parses `-rtNNN`, otherwise emits `0`. Dependencies/integration: shell helper for RT-kernel compatibility checks. Risks/study notes: only exact `-rt<number>` lines match; appended suffixes would fail parsing.
