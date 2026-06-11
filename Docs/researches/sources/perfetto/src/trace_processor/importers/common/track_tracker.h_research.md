# Research: sources/perfetto/src/trace_processor/importers/common/track_tracker.h

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/common/track_tracker.h`
Purpose: template-heavy public API for interning or force-creating tracks from compile-time blueprints. Core symbols are `InternTrack`, `CreateTrack`, `InternThreadTrack`, `InternTrackInner`, and `DimensionsToArgs`, with hashing-based interning via `tracks_`.
Integration: central bridge between blueprint declarations and `track_table` rows across the importer stack. Risks/study notes: `tracks_` keys only on `HashFromBlueprintAndDimensions`, not name/unit/args, so callers must not vary those for the same blueprint+dims; dynamic descriptions are explicitly unsupported despite public helper exposure; comments say 8 dimensions are supported, but the blueprint builders enforce `< 8`, i.e. at most 7.
