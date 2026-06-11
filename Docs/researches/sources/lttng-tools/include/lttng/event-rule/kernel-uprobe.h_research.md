# Research: sources/lttng-tools/include/lttng/event-rule/kernel-uprobe.h

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/event-rule/kernel-uprobe.h`
Purpose: public API for kernel uprobe event rules. Important symbols: constructor from `lttng_userspace_probe_location`, location getter, event-name get/set. Dependencies: base event-rule API and userspace-probe API. Integration role: user-facing configuration for ELF function or SDT probe attachment through kernel uprobes. Risks/study notes: synthesized default names encode location type (`elf:` or `sdt:` prefixes and colon-separated components); these names are descriptive, not necessarily stable identifiers for later matching logic.
