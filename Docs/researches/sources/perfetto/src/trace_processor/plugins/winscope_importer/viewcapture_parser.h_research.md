# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_parser.h

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_parser.h`
- Purpose: declares ViewCapture parsing entry points and helpers.
- Important symbols: `Parse`, `ParseView`, `AddDeinternedData`, context/parser members.
- Dependencies: packet-sequence generation, `ViewCaptureArgsParser`, Winscope context.
- Integration role: public API used by the Winscope importer for ViewCapture packets.
- Risks: helper signatures take mutable computed maps by non-const reference even though visible code only reads them.
- Study notes: parsing is split snapshot-first then per-view, mirroring storage layout.
