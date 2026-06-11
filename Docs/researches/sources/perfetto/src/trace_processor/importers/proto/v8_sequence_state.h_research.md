# Research: sources/perfetto/src/trace_processor/importers/proto/v8_sequence_state.h

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/v8_sequence_state.h`
Purpose: declares the V8 custom sequence state. It inherits `PacketSequenceStateGeneration::CustomState` and specializes `CustomStateTraits` so it can be keyed by `V8Tracker`.

Important symbols: caches for isolates, JS scripts, Wasm scripts, JS functions, and JS function names. Study note: unlike TrackEvent sequence state, this state is about interned-object memoization rather than delta decoding.
