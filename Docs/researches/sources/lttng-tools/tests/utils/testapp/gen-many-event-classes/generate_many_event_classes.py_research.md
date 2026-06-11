# Research: sources/lttng-tools/tests/utils/testapp/gen-many-event-classes/generate_many_event_classes.py

Source group: `group-007349-ef62b5e3d1f4`
Grouped report: `Docs/researches/groups/group-007349-ef62b5e3d1f4_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-many-event-classes/generate_many_event_classes.py`
Purpose: code generator for the many-event-classes testapp’s tracepoint providers and emit wrappers.

Important symbols/configuration: `generate_instrumentation_h/c()` emit LTTng UST provider definitions and probe source files; `generate_emit_events_h/c()` emits wrapper functions that call every generated tracepoint; CLI args `--output-dir`, `--event-class-count`, and `--event-source-count`.

Dependencies/integration: invoked from `Makefile.am`; generated headers use `lttng/tracepoint.h` and `tracepoint-event.h`. Licensing intentionally differs: generated headers get MIT in some paths, generated C files default to GPL-2.0-only.

Risks: generator writes files directly without atomic replacement; tracepoint macro naming is string-formatted and must stay aligned with the manual library list in `Makefile.am`; mixed SPDX defaults are easy to overlook.

Study notes: this script defines the effective scale of the stress workload. `emit_all_events()` iterates event-source-major then event-class-minor.
