# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-field-convert.hpp

Source group: `group-007324-5c439e7a1508`
Grouped report: `Docs/researches/groups/group-007324-5c439e7a1508_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-field-convert.hpp`
- Purpose: public declaration for converting UST ABI fields into internal trace fields.
- Important symbols: `create_trace_fields_from_ust_ctl_fields(...)` takes a `ust::trace_class`, raw field array/count, lookup root, and optional `ctl_field_quirks`.
- Dependencies/integration: bridges sessiond’s UST trace-class context into the decoder implemented in `ust-field-convert.cpp`.
- Risks/study notes: the function contract implies conversion depends on trace-class state, especially enumeration registration and ABI byte order.
