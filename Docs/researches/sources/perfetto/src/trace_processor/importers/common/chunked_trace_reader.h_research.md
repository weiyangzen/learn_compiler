# Research: sources/perfetto/src/trace_processor/importers/common/chunked_trace_reader.h

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/common/chunked_trace_reader.h`
Purpose: base interface for first-stage incremental parsers/tokenizers.

Important symbols/configuration:
- Pure virtual lifecycle: `Parse(TraceBlobView)`, `OnPushDataToSorter()`, `OnEventsFullyExtracted()`.
- Comments define the 3-phase parsing pipeline: chunk ingestion, push to sorter/storage, post-extraction cleanup.

Dependencies/integration:
- Shared contract for binary and text importers, including readers that bypass sorter and write storage directly.

Risks/study notes:
- Interface intentionally leaves buffering strategy to implementations.
- The split between `OnPushDataToSorter` and `OnEventsFullyExtracted` is central to understanding importer responsibilities.
