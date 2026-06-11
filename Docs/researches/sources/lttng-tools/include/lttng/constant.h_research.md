# Research: sources/lttng-tools/include/lttng/constant.h

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/constant.h`
Purpose: central exported constants/macros for API sizing and compatibility. Important symbols: `LTTNG_DEPRECATED`, `LTTNG_SYMBOL_NAME_LEN`, `LTTNG_NAME_MAX`, `LTTNG_HOST_NAME_MAX`, `LTTNG_PATH_MAX`, and PID limit constants. Dependencies: stdint/limits/sys types, with special handling for older glibc+C++ fixed-width limits. Integration role: shared ABI sizing contract across many public structs (`lttng_event`, `lttng_domain`, perf-counter context, etc.). Risks/study notes: these sizes are ABI-significant; changing them would break struct layouts and wire compatibility.
