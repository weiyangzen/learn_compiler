# Research: sources/lttng-modules/src/metadata-ctf-common.h

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/metadata-ctf-common.h`
Shared helper for metadata emitters: estimates the offset between the LTTng trace clock and realtime clock.

Important symbols:
`measure_clock_offset()` samples `trace_clock_read64()` before/after `ktime_get_real_ts64()`, averages the monotonic samples, converts realtime to trace-clock units, and returns `realtime - monotonic_avg`.

Dependencies and integration:
Requires `trace_clock_freq()`/`trace_clock_read64()` and disables interrupts around sampling for tighter correlation. Used by both metadata formats to describe clock origin/offset.

Risks/study notes:
The file is explicit that this is only an approximation. Negative offsets are legal. Conversion uses `do_div` when clock frequency is not nanosecond-based.
