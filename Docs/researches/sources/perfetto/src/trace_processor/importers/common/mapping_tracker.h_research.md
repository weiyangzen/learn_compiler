# Research: sources/perfetto/src/trace_processor/importers/common/mapping_tracker.h

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/mapping_tracker.h`
Defines the mapping tracker API and its indexing strategy. Important members are `mappings_by_id_`, `interned_mappings_`, name/build-id reverse index, per-`upid` user range maps, kernel/module maps, and per-`upid` JIT range delegates. Integration role is address-to-mapping resolution for stack profiling and symbolization. Study note: header comments capture an important limitation: “other” mappings exist because some data sources do not provide enough process context.
