# Research: sources/perfetto/protos/perfetto/trace/android/content/activityinfo.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/content/activityinfo.proto`
Purpose: enum mirror for Android screen orientation constants. Key symbols: `ActivityInfoProto.ScreenOrientation`. Dependencies: self-contained. Integration role: shared type source for WM/configuration protos. Risks/study: enum contains negative values, so readers/generators must preserve signed semantics.
