# Research: sources/perfetto/src/trace_processor/importers/art_method/art_method_tokenizer.cc

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/art_method/art_method_tokenizer.cc`
- Purpose: tokenizer for legacy ART method trace formats, supporting both non-streaming text-header traces and streaming opcode-based traces.
- Important symbols/config: detects mode from initial magic; parses `*version`, `*threads`, `*methods`, `*end` sections for non-streaming traces; streaming mode handles inline thread/method records plus a summary block; `kMinV3RecordSize` guards fixed-offset reads.
- Dependencies/integration: emits `ArtMethodEvent`s through a sorter stream backed by `ArtMethodParser`; uses `clock_tracker` to convert MONOTONIC timestamps.
- Risks/study notes: method metadata parsing mirrors Android Studio/perflib’s tolerant but idiosyncratic rules; record parsing assumes action bits in low two bits of `methodid_action`; incomplete traces hard-fail in `OnPushDataToSorter`.
