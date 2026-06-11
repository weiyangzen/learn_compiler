# Research: sources/perfetto/protos/perfetto/trace/interned_data/interned_data_extensions.json

Source group: `group-007476-df244e3ff851`
Grouped report: `Docs/researches/groups/group-007476-df244e3ff851_research.md`

## `sources/perfetto/protos/perfetto/trace/interned_data/interned_data_extensions.json`
Allocation registry for `InternedData` extension numbers. It reserves `1000-1099` for `perfetto_gpu`, `9000-9999` for tests, and leaves `1100-8999` unallocated. Integration role is governance rather than runtime behavior; risk is extension collisions if this file and proto extensions diverge.
