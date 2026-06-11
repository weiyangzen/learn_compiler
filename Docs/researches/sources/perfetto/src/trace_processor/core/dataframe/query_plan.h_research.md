# Research: sources/perfetto/src/trace_processor/core/dataframe/query_plan.h

Source group: `group-007498-8d5fdbc15b96`
Grouped report: `Docs/researches/groups/group-007498-8d5fdbc15b96_research.md`

## `sources/perfetto/src/trace_processor/core/dataframe/query_plan.h`
- Purpose: declares the serialized executable query-plan representation and the internal builder API.
- Important symbols: `RegisterInit` describes deferred runtime register binding; `QueryPlanImpl::ExecutionParams` stores cost, register count, filter count, output register, row estimates, and output stride; `QueryPlanImpl::Serialize/Deserialize` encode/decode the plan as Base64; `QueryPlanBuilder` exposes static `Build` and numerous private planner helpers plus `IndicesReg`.
- Dependencies: dataframe types/specs/register cache, interpreter bytecode/register/type APIs, `BitVector`, `Range`, `Slab`, `Span`, base64 utilities.
- Integration role: provides the contract between plan generation and execution. Plans are self-contained bytecode bundles plus enough metadata to bind live storage later.
- Risks: serialization is raw-memory-based over trivially copyable structs and bytecode vectors, so layout/ABI drift is a compatibility hazard across versions/build settings; deserialization trusts payload structure and uses `size_t`, which is platform-width-sensitive; `ExecutionParams` size is asserted to `32`, so field/layout changes are brittle by design.
- Study notes: `col_to_output_offset` and `output_per_row` are the crucial pieces that explain how cursor output rows encode multiple logical columns using one base row index plus per-nullable-column translated slots.
