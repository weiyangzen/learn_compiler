# Research: sources/perfetto/src/trace_processor/importers/proto/track_event_tracker.h

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/track_event_tracker.h`
Purpose: declares the UUID-to-track state machine for descriptor-based TrackEvent import. It exposes APIs for reserving descriptor metadata, resolving scope, interning tracks for begin/end/instant/counter/legacy events, and converting counter values.

Important symbols: `DescriptorTrackReservation` captures parent UUID, pid/tid, naming, counter metadata, UI ordering, and sibling merge behavior; `ResolvedDescriptorTrack` encapsulates resolved scope plus `utid`/`upid` and root-ness. Internal state caches descriptor reservations/resolutions, pid/utid-to-UUID mappings for reuse detection, first-packet markers, and range-of-interest start. Study note: this header is the best high-level map of TrackEvent descriptor semantics and is worth reading before parser/tokenizer details.
