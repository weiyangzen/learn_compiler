# Research: sources/perfetto/src/trace_redaction/collect_frame_cookies.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/collect_frame_cookies.cc`
- Purpose: extracts frame timeline cookies, reduces them to cookies belonging to the target package, and filters frame events accordingly.
- Important symbols: `CollectFrameCookies::Begin/Collect`, `ReduceFrameCookies::Build`, `FilterFrameEvents::Transform`, `KeepField`; local `Frame` descriptors for each frame subtype.
- Dependencies: `FrameCookie`, `ProcessThreadTimeline`, `proto_util`, frame-timeline pbzero messages.
- Integration role: preserves only app-relevant `FrameTimelineEvent` data by tying cookies to package-connected pids and later matching both start/end events on cookie.
- Risks/study notes: only start events populate global cookies because end events lack pid; reduction depends on both `context.package_uid` and `context.timeline`; malformed start submessages are silently ignored rather than erroring.
