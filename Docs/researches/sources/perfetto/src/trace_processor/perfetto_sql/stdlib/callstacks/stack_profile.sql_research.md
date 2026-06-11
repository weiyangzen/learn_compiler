# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/callstacks/stack_profile.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/callstacks/stack_profile.sql`
Purpose: builds a normalized callstack forest from stack-profile tables and exposes reusable macros for expanding/summarizing callsites. Important symbols: `_callstack_spf_summary`, `_callstack_spc_raw_forest`, `_callstack_spc_forest`, indexes on `callsite_id` and `parent_id`, macros `_callstacks_for_stack_profile_samples`, `_callstacks_for_callsites`, `_callstacks_for_callsites_weighted`, and `_callstacks_self_to_cumulative`. Dependencies: modules `graphs.hierarchy`, `graphs.scan`, `v8.jit`; tables like `stack_profile_frame`, `stack_profile_callsite`, `stack_profile_symbol`, `stack_profile_mapping`, and intrinsic JIT tables. Integration role: core infrastructure for stack unwinding, inline-frame expansion, demangling/JIT labeling, and cumulative aggregation. Risks/study notes: demangling is called out as expensive; `_callstacks_self_to_cumulative` currently assumes `self_count` in the input subquery, so weighted usage needs separate handling; V8/JIT naming has layered fallbacks that matter when symbol data is partial.
