# Research: sources/perfetto/src/trace_processor/importers/proto/pixel_modem_parser.cc

Source group: `group-007515-82c9442b31b7`
Grouped report: `Docs/researches/groups/group-007515-82c9442b31b7_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/pixel_modem_parser.cc`
- Purpose: turns Pixel modem Pigweed-tokenized blobs into Perfetto slices plus structured args.
- Key symbols: `SplitUpModemString` parses a non-Pigweed key/value format using Unicode delimiters; ctor interns arg keys (`raw_template`, `token_id`, `token_id_hex`, `packet_ts`); `SetDatabase` installs the Pigweed detokenizer; `ParseEvent` detokenizes, extracts `domain`/`format`, and emits a scoped slice.
- Dependencies/integration: relies on `pigweed::PigweedDetokenizer`, `TraceProcessorContext`, `TrackTracker`, `SliceTracker`, `ArgsTracker`, and `TraceStorage`; uses a static `tracks::SliceBlueprint` to create per-domain `"pixel_modem_event"` tracks named `"Pixel Modem Events"` or `"Pixel Modem Events: <domain>"`.
- Risks/study notes: malformed modem strings are partially ignored rather than rejected; missing `format` falls back to the full detokenized string as slice name; Pigweed args are assumed numeric variants only (`int64_t`/`uint64_t`/`double`); arg names embed the token id, which is useful for debugging but can create many distinct interned strings.
