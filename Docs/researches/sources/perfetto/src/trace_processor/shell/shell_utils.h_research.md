# Research: sources/perfetto/src/trace_processor/shell/shell_utils.h

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/shell/shell_utils.h`
Purpose: declarations for shell utility helpers.

Important symbols/configuration: exposes `StderrSupportsColors`, `PrintStats`, and `ExportTraceToDatabase`.

Dependencies/integration: imported by multiple shell units.

Risks/study notes: utility boundary is broad: both UX formatting and data export live here.
