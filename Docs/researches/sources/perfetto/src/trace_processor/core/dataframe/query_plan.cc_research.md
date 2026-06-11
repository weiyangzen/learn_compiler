# Research: sources/perfetto/src/trace_processor/core/dataframe/query_plan.cc

Source group: `group-007498-8d5fdbc15b96`
Grouped report: `Docs/researches/groups/group-007498-8d5fdbc15b96_research.md`

## `sources/perfetto/src/trace_processor/core/dataframe/query_plan.cc`
- Purpose: implements query plan construction, register initialization mapping, filter ordering, index selection, output layout planning, cost/row-count estimation, and many planner optimizations.
- Important symbols: `FilterPreference`, `GetSortedFilterArgs`, `GetBestIndexForFilterSpecs`, `QueryPlanBuilder::Build`, `Filter`, `Distinct`, `Sort`, `MinMax`, `Output`, `IndexConstraints`, `TrySortedConstraint`, `EnsureIndicesAreInSlab`, `AddRawOpcode`, and `QueryPlanImpl::GetRegisterInitValue`.
- Dependencies: dataframe storage/index metadata, `DataframeRegisterCache`, interpreter bytecode builder/opcode families/register/value types, `BitVector`, `Range`, `Span`, `Slab`, status helpers.
- Integration role: this is the planner core. It turns dataframe metadata plus `FilterSpec`/`DistinctSpec`/`SortSpec`/`LimitSpec`/`cols_used` into executable interpreter bytecode and execution metadata consumed by cursors or other executors.
- Risks: planner behavior depends on many metadata invariants such as correct `sort_state`, `duplicate_state`, specialized storage availability, and nullability semantics; output-column selection compresses all column indices `>=64` onto bit 63; serialized plans embed register init assumptions that must match runtime structures; scratch-register lifecycle and in-place span rewrites are subtle.
- Study notes: key design pattern is “range until forced to materialize.” The planner preserves a cheap `Range` as long as possible, only allocating slabs/spans when needed for non-contiguous operations, sorting, distinct, null translation, or output packing.
