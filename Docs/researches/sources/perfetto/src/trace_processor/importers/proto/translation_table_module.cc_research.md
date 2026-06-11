# Research: sources/perfetto/src/trace_processor/importers/proto/translation_table_module.cc

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/translation_table_module.cc`
Purpose: imports translation tables from `TracePacket.translation_table` and loads them into deobfuscation/lookup helpers. It is tokenizer-only: packets are consumed immediately without a later parse stage.

Important symbols: `TokenizePacket` branches across Chrome histogram, Chrome user event, performance mark, slice-name, process-track-name, and Chrome study tables. Each `Parse*Rules` method iterates protobuf map-entry messages and forwards rules into `args_translation_table`, `slice_translation_table`, or `process_track_translation_table`. Risk/study note: only one translation-table subtype is handled per packet because of the `if/else if` chain.
