# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-tracer-core.h

Source group: `group-007375-3a45787d8486`
Grouped report: `Docs/researches/groups/group-007375-3a45787d8486_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-tracer-core.h`
- Purpose: internal core header exposing lock/init hooks and cross-module helpers used throughout the UST runtime.
- Important symbols: `ust_lock`, `ust_lock_nocheck`, `ust_unlock`; per-thread init entry points such as `lttng_ust_common_init_thread` and namespace/procname/perf initializers; notification helpers like `lttng_event_notifier_notification_send`.
- Configuration details: perf-related declarations are compiled conditionally under `HAVE_LINUX_PERF_EVENT_H`, with inline no-op fallbacks otherwise.
- Dependencies: includes URCU arch/list headers, `lttng/ust-tracer.h`, ring-buffer context definitions, and logging.
- Integration role: acts as the shared private contract between communication, ABI, statedump, and event/context code.
- Risks: this header defines hidden-visibility interfaces only; callers must match the intended locking/initialization semantics, especially around constructors, signal handlers, and fork handling.
- Study notes: this file is useful as an index of the runtime subsystems that exist even when their implementations are outside this manifest slice.
