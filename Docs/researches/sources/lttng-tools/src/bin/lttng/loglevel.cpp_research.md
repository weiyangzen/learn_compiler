# Research: sources/lttng-tools/src/bin/lttng/loglevel.cpp

Source group: `group-007327-2d0f7f34e901`
Grouped report: `Docs/researches/groups/group-007327-2d0f7f34e901_research.md`

## `sources/lttng-tools/src/bin/lttng/loglevel.cpp`
- Implements bidirectional name/value conversion and range parsing for generic LTTng, Log4j, Log4j2, JUL, and Python loglevels.
- Important symbols are the static name/value tables, `lookup_value_from_name()`, `loglevel_parse_range_string_common()`, the per-domain `*_name_to_value` and `*_parse_range_string` functions, and the reverse `*_value_to_name` helpers. Dependencies are mostly enum definitions from `lttng/lttng.h` and `ARRAY_SIZE`.
- Integration role is shared parsing logic for event-rule and logging-domain commands. Risks/study notes: matching is case-insensitive for direct lookup but range parsing uses prefix/exact checks with slightly different rules, and there is a visible typo entry `"PYTNON_DEBUG"` in the Python table.
