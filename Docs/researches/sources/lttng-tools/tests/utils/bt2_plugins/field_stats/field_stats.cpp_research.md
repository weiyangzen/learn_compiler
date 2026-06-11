# Research: sources/lttng-tools/tests/utils/bt2_plugins/field_stats/field_stats.cpp

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/utils/bt2_plugins/field_stats/field_stats.cpp`
- Purpose: implements a BT2 sink component that computes per-field min/max statistics over event payload members and prints a summary on stream end.
- Important symbols: `field_stats` state struct, `stats_value_print_summary()`, `member_stats_set_min_max()`, `member_stats_update_min_max()`, `update_stats()`, `field_stats_initialize/graph_is_configured/consume/finalize`.
- Dependencies: BT2 message/field/value APIs, local RAII wrappers, `fmt` specialization for `bt_field_class_type`, stdout printing.
- Integration role: reusable test plugin for validating decoded trace contents and field ranges in BT2 graph-based tests.
- Risks/study notes: only scalar-ish payload members are handled; arrays, structures, and BLOBs are skipped, while unsupported types raise hard errors. The sink assumes a single event class after first event and asserts pointer equality for later ones.
