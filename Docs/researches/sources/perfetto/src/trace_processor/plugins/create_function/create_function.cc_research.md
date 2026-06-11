# Research: sources/perfetto/src/trace_processor/plugins/create_function/create_function.cc

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/create_function/create_function.cc`
Defines SQL functions `create_function` and `experimental_memoize`. `CreateFunction::Step` validates three text args, parses a function prototype and return type, then delegates to `PerfettoSqlConnection::RegisterLegacyRuntimeFunction`; `ExperimentalMemoize::Step` enables memoization for an existing SQL function. Integration is entirely through plugin `RegisterFunctions`; main risks are runtime SQL definition failures surfacing only at call time and narrow accepted signatures/types enforced by parser helpers.
