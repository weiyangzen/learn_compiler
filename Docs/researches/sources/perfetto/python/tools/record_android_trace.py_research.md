# Research: sources/perfetto/python/tools/record_android_trace.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/tools/record_android_trace.py`
Purpose: user-facing Android trace recording tool with shorthand event flags, full-config mode, sideload fallback, browser serving/opening, and optional reporter API extraction.

Important symbols/configuration: `setup_arguments()` defines short trace config flags, browser/UI URL options, sideload controls, and full-config/reporter mode. `start_trace()` probes device SDK/ABI, may push `tracebox`, launches `perfetto --background`, polls process liveness over adb, pulls the resulting `.pftrace`, and optionally serves it via a local HTTP server compatible with `ui.perfetto.dev`.

Dependencies/integration: deeply tied to `adb`, Perfetto prebuilts, browser launching, and Android filesystem conventions.

Risks/study notes: long-running adb polling tries to survive transient failures but still mixes tracing state with transport health. HTTP serving is single-file and blocks until the UI fetches the trace once.
