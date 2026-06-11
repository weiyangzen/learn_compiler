# Research: sources/perfetto/src/trace_redaction/collect_frame_cookies.h

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/collect_frame_cookies.h`
- Purpose: declares cookie collection, reduction, and frame-event filtering primitives.
- Important symbols: `CollectFrameCookies`, `ReduceFrameCookies`, `FilterFrameEvents`.
- Dependencies: `trace_redaction_framework.h`, `protozero::Field`, `TracePacket` pbzero.
- Integration role: supplies a three-stage pipeline around frame-timeline redaction.
- Risks/study notes: header declares private `OnTimelineEvent(...)` but the implementation does not define/use it; that looks like stale API surface.
