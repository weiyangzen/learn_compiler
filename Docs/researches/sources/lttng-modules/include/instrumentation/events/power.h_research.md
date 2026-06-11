# Research: sources/lttng-modules/include/instrumentation/events/power.h

Source group: `group-007296-d691c34559c4`
Grouped report: `Docs/researches/groups/group-007296-d691c34559c4_research.md`

## `sources/lttng-modules/include/instrumentation/events/power.h`
- Purpose: CPU idle/frequency, suspend, wakeup-source, deprecated power, clock, and power-domain tracepoints.
- Important symbols/configuration: Reusable classes `power_cpu`, `power_wakeup_source`, `power_clock`, and `power_domain`; compatibility scaffolding keeps deprecated `trace_power_*` APIs available even when `CONFIG_EVENT_POWER_TRACING_DEPRECATED` is off.
- Dependencies/integration: Hooks into generic power-management trace naming; uses small fixed payloads and some multi-include guards to avoid duplicate enum/constant declarations.
- Risks/study notes: The deprecated compatibility layer is the main subtlety; distinguish modern `power_cpu_*`/`power_clock_*` events from legacy `power_start/power_end/power_frequency`.
