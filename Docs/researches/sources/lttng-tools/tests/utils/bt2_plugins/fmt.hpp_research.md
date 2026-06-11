# Research: sources/lttng-tools/tests/utils/bt2_plugins/fmt.hpp

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/utils/bt2_plugins/fmt.hpp`
- Purpose: provides a `fmt::formatter` specialization for `bt_field_class_type`.
- Important symbols: `formatter<bt_field_class_type>`, exhaustive `switch` mapping enum values to printable names.
- Dependencies: `common/format.hpp`, BT2 enum definitions.
- Integration role: supports readable error/report formatting in BT2 test plugins, especially `field_stats.cpp`.
- Risks/study notes: default case aborts, so newly added BT2 enum values require code updates or tests may crash instead of degrade gracefully.
