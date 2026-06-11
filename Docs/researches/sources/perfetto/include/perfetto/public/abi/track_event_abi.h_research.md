# Research: sources/perfetto/include/perfetto/public/abi/track_event_abi.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/abi/track_event_abi.h`
- Purpose: shared ABI definitions for track-event categories, timestamps, tracks, and event kinds.
- Key symbols: category descriptor/impl, `perfetto_te_any_categories`, enabled atomics, category callbacks, timestamp enums and `PerfettoTeGetTimestamp`, `PerfettoTeRegisteredTrackImpl`, `PerfettoTeType`.
- Dependencies/integration: base layer for both high-level and low-level track-event ABIs.
- Risks/study notes: category descriptors must outlive registration; enabled-state is exposed as atomic pointer for fast-path checks; timestamp mode constants are encoded numerically and appear wire-format-aligned.
