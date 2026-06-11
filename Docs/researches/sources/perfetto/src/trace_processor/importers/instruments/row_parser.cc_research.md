# Research: sources/perfetto/src/trace_processor/importers/instruments/row_parser.cc

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/instruments/row_parser.cc`
- Purpose: converts sorted Instruments `Row` samples into Perfetto process/thread/stack sample tables and mappings.
- Important symbols: `Parse`, `GetDummyMapping`, `binary_to_mapping_`, `dummy_mappings_`.
- Dependencies: process/mapping/stack-profile trackers, address-range/mapping types, `RowDataTracker`, storage/context, `BuildId`.
- Integration role: back-end for Instruments importer after XML tokenization and clock synchronization.
- Risks: assumes every parsed sample row has valid `thread->process`; missing binary data falls back to per-process dummy mappings, which preserves samples but reduces symbol/mapping fidelity. Non-leaf PC adjustment (`--pc`) is heuristic and architecture-agnostic.
- Study notes: uses binary `load_addr`/`max_addr` to synthesize user mappings and interns frames relative to mapping base; sample rows are inserted into `instruments_sample_table`.
