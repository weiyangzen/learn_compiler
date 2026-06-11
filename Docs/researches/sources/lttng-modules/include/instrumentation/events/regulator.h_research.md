# Research: sources/lttng-modules/include/instrumentation/events/regulator.h

Source group: `group-007297-2c226a9bd1d3`
Grouped report: `Docs/researches/groups/group-007297-2c226a9bd1d3_research.md`

## `sources/lttng-modules/include/instrumentation/events/regulator.h`
- Purpose: defines LTTng tracepoints for regulator lifecycle and voltage-setting activity.
- Important symbols: `TRACE_SYSTEM regulator`; event classes `regulator_basic`, `regulator_range`, `regulator_value`; instances such as `regulator_enable`, `regulator_disable`, `regulator_set_voltage`, `regulator_set_voltage_complete`.
- Data captured: always the regulator `name`; optionally `min`/`max` voltage range or a single `val`.
- Dependencies: `lttng/tracepoint-event.h`, `linux/ktime.h`, and `lttng/define_trace.h`.
- Integration role: thin compatibility layer mapping kernel regulator events into CTF fields with minimal duplication via event classes.
- Risks/study notes: very small surface; comment guard trailer says `_TRACE_POWER_H`, which looks stale but only affects comment readability. `ktime.h` is included but not used in the visible code.
