# Research: sources/perfetto/protos/third_party/chromium/sources.gni

Source group: `group-007478-1fe7014f81c1`
Grouped report: `Docs/researches/groups/group-007478-1fe7014f81c1_research.md`

## `sources/perfetto/protos/third_party/chromium/sources.gni`
- Purpose: central source list and descriptor-root selection for Chromium typed-event proto generation.
- Important symbols: `chrome_track_event_sources` currently lists `chrome_enums.proto` and `chrome_track_event.proto`; `chrome_track_event_descriptor_source` points to the import wrapper.
- Dependencies: consumed by `third_party/chromium/BUILD.gn`.
- Integration role: prevents duplication between build definitions and descriptor-generation setup.
- Risks: the comment makes the maintenance rule explicit: adding a new proto requires updating this list, and if multiple files exist the wrapper must stay current too.
- Study note: this file is small but operationally important because build/descriptor skew starts here.
