# Research: sources/perfetto/src/trace_processor/importers/primes/BUILD.gn

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/primes/BUILD.gn`
- Purpose: GN target for Primes trace tokenizer/parser.
- Key target: `primes` source set with tokenizer/parser pair.
- Dependencies: primes proto `cpp` and `zero`, common importer infra, sorter/storage/types, and trace blob reader.
- Study notes: separate target indicates Primes ingestion is an optional importer path, not folded into general proto importer here.
