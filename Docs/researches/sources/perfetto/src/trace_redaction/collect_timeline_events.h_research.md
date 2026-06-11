# Research: sources/perfetto/src/trace_redaction/collect_timeline_events.h

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/collect_timeline_events.h`
- Purpose: declares the timeline-building collector.
- Important symbols: `class CollectTimelineEvents`.
- Dependencies: `trace_redaction_framework.h`, `TracePacket` pbzero.
- Integration role: pipeline stage that materializes later `PidConnectsToUid` queries.
- Risks/study notes: header scope is narrow and intentionally hides the specific event parsing helpers implemented in the `.cc`.
