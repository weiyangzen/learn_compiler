# Research: sources/perfetto/src/traced/probes/initial_display_state/initial_display_state_data_source.cc

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/initial_display_state/initial_display_state_data_source.cc`
Purpose: emits `initial_display_state` packets by reading Android system properties for screen state and brightness, optionally on a polling schedule. Construction decodes `AndroidPolledStateConfig`, enforcing a minimum poll interval of 100 ms if polling is enabled.

Important symbols/configuration: `Start` immediately calls `Tick`; `Tick` aligns periodic execution to wall-clock boundaries and then calls `WriteState`; `WriteState` writes boot-time timestamps, reads `debug.tracing.screen_state` and `debug.tracing.screen_brightness`, converts them to int/double, conditionally populates the packet, finalizes, and flushes every write. Risks/study notes: this is Android-only in practice, with non-Android builds logging an error and returning `nullopt`; aggressive flushing trades space for reliability in slow-writing/discard-buffer scenarios.
