# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-clock-class.cpp

Source group: `group-007323-dfbabbccc6fc`
Grouped report: `Docs/researches/groups/group-007323-dfbabbccc6fc_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-clock-class.cpp`
Purpose: builds a sessiond trace clock descriptor backed by liblttng-ust’s process clock callbacks and computes an initial realtime-to-monotonic correlation offset.

Important symbols/configuration: `CLOCK_OFFSET_SAMPLE_COUNT` controls sampling attempts; `sample_clock_read64()`, `sample_clock_frequency()`, `sample_clock_uuid()`, `sample_clock_name()`, `sample_clock_description()` pull UST clock callbacks; `measure_single_clock_offset()` takes paired monotonic samples around `CLOCK_REALTIME`; `measure_clock_offset()` keeps the lowest-latency sample; `ust::clock_class` constructor forwards all values into base `trace::clock_class`.

Dependencies/integration: depends on `<lttng/ust-clock.h>` callback getters plus common exception/time helpers. It is effectively the UST-specific adapter that materializes metadata clock properties used by trace classes.

Risks: offset estimation is approximate and assumes lowest measurement latency is best. Failures in callback lookup or UUID parsing throw exceptions, so clock initialization is not best-effort.

Study notes: the code is straightforward; the subtlety is why offset can be negative and why multiple samples are taken. This is metadata-generation support, not runtime packet timestamp conversion logic.
