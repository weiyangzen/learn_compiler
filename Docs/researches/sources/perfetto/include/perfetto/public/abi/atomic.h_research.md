# Research: sources/perfetto/include/perfetto/public/abi/atomic.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/abi/atomic.h`
- Purpose: cross-language atomic abstraction that normalizes C11 and C++11 atomic syntax/macros.
- Key symbols: `PERFETTO_ATOMIC(TYPE)`, load/store macro aliases, memory-order aliases.
- Dependencies/integration: included by ABI headers so the same public structs can compile as C or C++.
- Risks/study notes: explicitly assumes C11 and C++11 atomic binary compatibility even though standards do not guarantee it; that is an ABI-sensitive assumption.
