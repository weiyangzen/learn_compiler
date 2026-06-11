# Research: sources/perfetto/protos/perfetto/trace/android/view/displayinfo.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/view/displayinfo.proto`
Purpose: logical display characteristics. Key symbols: `DisplayInfoProto` width/height/app bounds/name/flags/cutout/type. Dependencies: imports `displaycutout.proto`. Integration role: nested inside WM display content dumps. Risks/study: only a subset of Android `DisplayInfo` is represented; many ints are raw and untyped.
