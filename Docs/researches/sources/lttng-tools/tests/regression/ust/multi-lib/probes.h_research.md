# Research: sources/lttng-tools/tests/regression/ust/multi-lib/probes.h

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/multi-lib/probes.h`
Purpose: parameterized UST tracepoint header for provider `multi`, used to generate many metadata-shape variants from one file via `ACTIVATE_PROBES_*` defines. It exercises field-name/type/order differences, enum declarations, float vs integer encodings, hex encodings, and “almost identical” probe layouts for comparator/regression coverage.
Study notes: depends on `lttng/tracepoint.h` and final inclusion of `lttng/tracepoint-event.h`; ABI-sensitive symbols are `TRACEPOINT_EVENT(multi, tp, ...)` and `TRACEPOINT_ENUM(multi, enum_a, ...)`. Main risk is intentional schema drift across variants: tests relying on exact metadata equality/order can break if field order, enum labels, or signedness change.
