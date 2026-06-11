# Research: sources/perfetto/src/trace_processor/importers/art_method/art_method_parser.h

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/art_method/art_method_parser.h`
- Purpose: declares the sorter sink for ART method events.
- Important symbols: stores interned arg keys for `"pathname"` and `"line_number"`.
- Integration role: thin endpoint layer after tokenizer/sorter.
- Risks/study notes: parser-side state is minimal; most correctness issues will originate in tokenizer format handling.
