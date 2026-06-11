# Research: sources/lttng-tools/include/lttng/event-rule/kernel-syscall.h

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/event-rule/kernel-syscall.h`
Purpose: public API for Linux kernel syscall event rules. Important symbols: emission-site enum, constructor, name-pattern get/set, filter get/set, emission-site getter. Dependencies: base event-rule API. Integration role: user-facing syscall matcher configuration, including entry/exit scoping. Risks/study notes: names explicitly omit the `sys_` prefix; unset pattern/filter carry wildcard/true semantics, which callers must interpret distinctly from invalid input.
