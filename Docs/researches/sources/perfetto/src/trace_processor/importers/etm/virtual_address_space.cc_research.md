# Research: sources/perfetto/src/trace_processor/importers/etm/virtual_address_space.cc

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etm/virtual_address_space.cc`
Purpose: constructs and queries slab-decomposed address-space timelines. `Builder::AddMapping` loads content from registered files when available, `Build` splits mappings on all address vertices into non-overlapping slabs, and `FindMapping` performs a single `lower_bound` by address/time.
Integration: core data structure that makes ETM mapping resolution fast enough for decode-time use. Risks/study notes: file-content loading requires the requested file range to exist and currently copies bytes; slab decomposition can grow with overlap complexity, though comments argue overlaps should be rare.
