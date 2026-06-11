# Research: sources/perfetto/src/trace_redaction/collect_frame_cookies_unittest.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/collect_frame_cookies_unittest.cc`
- Purpose: unit-tests cookie extraction, reduction through timeline/package membership, and final packet filtering for start/end frame events.
- Important symbols: helpers for each frame subtype, `CollectCookies`, parameterized tests over `FrameCookieType`.
- Dependencies: generated frame timeline and trace packet protos, `ProcessThreadTimeline`, status matchers.
- Integration role: documents semantics that start events establish pid association, end events are retained only by cookie membership.
- Risks/study notes: visible typos in comments/test names (`amd`, `hnas`, `coookie`); two end-event tests are mistakenly declared with fixture `TransformStartCookiesTest` instead of `TransformEndFrameCookiesTest`, which is easy to miss when extending coverage.
