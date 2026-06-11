# Research: sources/lttng-tools/src/common/event-field-value.cpp

Source group: `group-007331-0fbf11b10e4a`
Grouped report: `Docs/researches/groups/group-007331-0fbf11b10e4a_research.md`

## `sources/lttng-tools/src/common/event-field-value.cpp`
- Purpose: tagged-union-style heap objects representing decoded event field values, including integers, enums with labels, reals, strings, arrays, and blobs.
- Important symbols: creation/destruction APIs per subtype, enum label appenders, array append/getters, blob accessors, and typed `*_get_value` functions returning status enums.
- Dependencies/integration/risks: uses dynamic pointer arrays for enum labels and array elements; arrays can contain `nullptr` to represent unavailable elements; ownership is strict and recursive, so callers must not reuse child pointers after append; type mismatches return status errors rather than coercing.
