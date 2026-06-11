# Research: sources/perfetto/include/perfetto/public/fnv1a.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/fnv1a.h`
- Purpose: small inline 64-bit FNV-1a hash helper.
- Key symbols: `PerfettoFnv1a`.
- Dependencies/integration: only depends on compiler cast macro; likely used for stable hashing/interning keys.
- Risks/study notes: straightforward byte-wise hash, no salting or cryptographic guarantees.
