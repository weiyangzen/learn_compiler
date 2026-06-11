# Research: sources/perfetto/src/traced/probes/ftrace/tracefs.cc

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/ftrace/tracefs.cc`
Purpose: concrete wrapper around tracefs/sysfs operations for enabling events, managing triggers, reading metadata, controlling tracing state, and accessing per-CPU buffers. It centralizes all kernel-facing file I/O and capability probing for the ftrace probe stack.

Important symbols/configuration: mount-point discovery via `kTracingPaths`; event enable/disable with fallback to `set_event`; kprobe creation/removal via `kprobe_events`; synthetic trigger management for `rss_stat_throttled` and `suspend_resume_minimal`; CPU buffer sizing, clock management, tracing toggles, and offline-CPU-aware `ClearTrace`. Dependencies/integration: used by translation-table construction, predefined/vendor tracepoint discovery, controller/reset logic, and readers. Risks/study notes: behavior is inherently race-prone with other tracefs users; many methods are best-effort and depend on kernel/file permissions; trigger strings are kernel-interface-sensitive.
