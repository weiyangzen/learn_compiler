# Research: sources/lttng-modules/include/instrumentation/events/rpm.h

Source group: `group-007297-2c226a9bd1d3`
Grouped report: `Docs/researches/groups/group-007297-2c226a9bd1d3_research.md`

## `sources/lttng-modules/include/instrumentation/events/rpm.h`
- Purpose: traces runtime PM internal operations and integer return sites.
- Important symbols: event class `rpm_internal`; instances `rpm_suspend`, `rpm_resume`, `rpm_idle`; standalone event `rpm_return_int`.
- Data captured: `dev_name(dev)`, PM state counters/flags (`usage_count`, `disable_depth`, `runtime_auto`, `request_pending`, `irq_safe`, `child_count`), plus `flags`, return `ret`, and instruction pointer `ip`.
- Dependencies: `struct device`, `dev->power` fields, `atomic_read`, `dev_name`, `linux/ktime.h`, LTTng tracepoint headers.
- Integration role: instruments runtime PM paths with detailed per-device state snapshots useful for debugging PM reference leaks or unexpected suspend/resume behavior.
- Risks/study notes: dereferences deep `dev->power` fields directly, so correctness depends on upstream field stability; `ktime.h` is included but not visibly used here.
