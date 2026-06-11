# Research: sources/sysprof/src/libsysprof/sysprof-callgraph-categorize.c

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-callgraph-categorize.c`
- Purpose: internal category assignment for a callgraph node based on binary nickname and symbol name.
- Important symbols/config: `_sysprof_callgraph_node_categorize()` pulls `node->summary->symbol` and delegates to `sysprof_categories_lookup()`.
- Dependencies/integration: sits on top of the categories resource parser and the private `SysprofSymbol` fields such as `binary_nick`.
- Risks/study notes: if `binary_nick` is missing, categorization is skipped; no fallback heuristics beyond the rules table.
