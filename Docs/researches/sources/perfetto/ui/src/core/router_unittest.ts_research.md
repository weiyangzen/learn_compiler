# Research: sources/perfetto/ui/src/core/router_unittest.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/router_unittest.ts`
- Purpose: coverage for route parsing and route/search arg precedence.
- Important symbols/config: tests search vs fragment parsing, `+` decoding, nested fragment parsing, page/subpage splitting, boolean coercion, and invalid arg coercion.
- Dependencies/integration: validates behavior expected by router consumers and route schema coercion.
- Risks/study notes: no tests for `local_cache_key` propagation or livelock rewriting.
