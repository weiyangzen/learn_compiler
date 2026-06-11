# Research: sources/lttng-tools/tests/unit/test_uprobe_event_rule_event_name.cpp

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/unit/test_uprobe_event_rule_event_name.cpp`
- Purpose: checks auto-generated event names for kernel uprobe event rules built from userspace probe locations.
- Important symbols: `lttng_event_rule_kernel_uprobe_create()`, `..._get_event_name()`, function lookup via ELF and SDT tracepoint lookup methods.
- Dependencies: `lttng/lttng.h`, RAII wrappers, string-view helper.
- Integration role: locks down external naming format for function uprobes (`elf:path:function`) and SDT uprobes (`sdt:path:provider:name`).
- Risks/study notes: this is naming-only coverage; it does not validate probe resolution or runtime attachability.
