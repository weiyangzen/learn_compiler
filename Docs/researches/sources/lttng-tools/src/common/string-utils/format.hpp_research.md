# Research: sources/lttng-tools/src/common/string-utils/format.hpp

Source group: `group-007336-3c12b2c48cb0`
Grouped report: `Docs/researches/groups/group-007336-3c12b2c48cb0_research.md`

## `sources/lttng-tools/src/common/string-utils/format.hpp`
Single macro header defining `MAX_INT_DEC_LEN(val)` as an upper bound for decimal textual length of an integer-like value. Integration role is compile-time buffer sizing, notably in trace-chunk naming/logging paths. Study note: it is intentionally conservative, not exact.
