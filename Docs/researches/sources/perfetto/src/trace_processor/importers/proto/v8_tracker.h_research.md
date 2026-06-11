# Research: sources/perfetto/src/trace_processor/importers/proto/v8_tracker.h

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/v8_tracker.h`
Purpose: declares the V8 stateful tracker. It exposes isolate/script/function interning plus code-load and move APIs.

Important symbols: `IsolateKey` hashes `(upid, isolate_id)`; `IsolateCodeRanges` and `SharedCodeRanges` model heap/embedded-blob code coverage; multiple indices memoize interned entities. Study note: this header shows V8’s design center is address-range ownership and JIT cache lookup, not just table insertion.
