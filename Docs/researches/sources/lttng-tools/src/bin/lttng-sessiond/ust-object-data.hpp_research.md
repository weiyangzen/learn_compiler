# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-object-data.hpp

Source group: `group-007324-5c439e7a1508`
Grouped report: `Docs/researches/groups/group-007324-5c439e7a1508_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-object-data.hpp`
- Purpose: declares the move-only RAII wrapper for UST object-data pointers.
- Important symbols: `duplicate()`, `get()`, `release()`, deleted copy operations, private `_cleanup()`.
- Dependencies/integration: wraps objects obtained from UST consumer-side APIs and later resent to apps in per-UID sharing flows.
- Risks/study notes: comments clarify this is not generic ownership: release must inform UST via `lttng_ust_ctl_release_object()` before freeing memory.
