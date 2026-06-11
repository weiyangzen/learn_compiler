# Research: sources/perfetto/src/trace_processor/importers/instruments/instruments_xml_tokenizer.h

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/instruments/instruments_xml_tokenizer.h`
- Purpose: declares the XML tokenizer wrapper with PIMPL.
- Important symbols: `Parse`, `OnPushDataToSorter`, nested forward-declared `Impl`.
- Dependencies: chunked reader, trace blob view, row/sorter/context types.
- Integration role: public importer-facing shell around Expat-driven implementation.
- Risks: completion semantics depend entirely on `OnPushDataToSorter` calling `Impl::End`; `OnEventsFullyExtracted` does nothing.
