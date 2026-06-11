# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/devfreq.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/devfreq.sql`
Purpose: expose Linux devfreq counters, especially ARM DSU frequency.

Important symbols/configuration: `_get_devfreq_counters(device_name)` filters `track.type = 'linux_device_frequency'` and `linux_device` dimension arg via glob, then applies `counter_leading_intervals!`; `linux_devfreq_dsu_counter` unions two name patterns.

Dependencies: `counters.intervals`, `counter`, `track`, `extract_arg`.

Integration role: device-frequency counterpart to CPU frequency utilities.

Risks/study notes: device matching is glob-based and may capture unintended names; comments note data only exists with `devfreq/devfreq_frequency` enabled.
