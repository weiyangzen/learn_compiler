# Research: sources/perfetto/src/traced/probes/ftrace/vendor_tracepoints.cc

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/ftrace/vendor_tracepoints.cc`
Purpose: discovers vendor atrace categories either by interrogating the atrace HAL or by parsing the Android 14+ vendor category file. It converts discovered/enabled event names into `GroupAndName` lists and can filter them for tracefs accessibility.

Important symbols/configuration: HAL discovery toggles categories one at a time around `Tracefs::ReadEnabledEvents`; file parsing treats non-indented lines as category names and indented `group/event` lines as members; `ParseEventLine` validates path structure and returns `base::Status`. Risks/study notes: HAL-based discovery is stateful and temporarily clears/enables events, so it assumes exclusive enough access; file parsing is intentionally strict about malformed entries.
