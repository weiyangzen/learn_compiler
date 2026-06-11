# Research: sources/sysprof/src/sysprof/sysprof-dbus-section.c

Source group: `group-007639-4163278b1f5e`
Grouped report: `Docs/researches/groups/group-007639-4163278b1f5e_research.md`

## `sources/sysprof/src/sysprof/sysprof-dbus-section.c`
DBus-focused section widget with a chart, scrubber, column view, and template callbacks for formatting DBus metadata. Important helpers are `flags_to_string()`, `format_message_type()`, `format_serial()`, `format_bus_type()`, and `format_size()`. Dependencies include GDBus enums/flags, chart widgets, document DBus message types, and a DBus utility widget. Risks: `g_type_class_ref()` results are never unreffed, and `flags_to_string()` will emit raw hex residue for unknown bits, which is useful but indicates incomplete symbolic coverage.
