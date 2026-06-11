# Research: sources/perfetto/src/trace_processor/util/args_utils.h

Source group: `group-007539-0e5f5706524d`
Grouped report: `Docs/researches/groups/group-007539-0e5f5706524d_research.md`

## `sources/perfetto/src/trace_processor/util/args_utils.h`
- Purpose: declarations for `ArgNode`, `ArgSet`, `ArgExtractor`, and inline helpers to read `Variadic` values from `ArgTable`.
- Important symbols: `ArgNode::Type`, `ArgSet::root/AppendArg/Clear`, `ArgExtractor` with reusable filtered cursor, overloaded `GetArgValue`.
- Dependencies/integration: ties together metadata tables, dataframe filtering, storage, string pool null IDs, and `Variadic`.
- Risks/study notes: `ArgExtractor::Get` returns `uint32_t::max()` as sentinel rather than optional; `GetArgValue` trusts `storage.GetVariadicTypeForId(...)` and column presence/layout.
