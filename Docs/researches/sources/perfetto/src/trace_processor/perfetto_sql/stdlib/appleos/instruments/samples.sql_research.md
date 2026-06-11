# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/appleos/instruments/samples.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/appleos/instruments/samples.sql`
Purpose: derives summarized callstack sample trees for Apple Instruments traces. Important symbols: inclusion of `callstacks.stack_profile`; `_appleos_instruments_raw_callstacks` from `_callstacks_for_callsites!`; index `_appleos_instruments_raw_callstacks_parent_id_idx`; and final `appleos_instruments_samples_summary_tree` with `self_count` and `cumulative_count`. Dependencies: `instruments_sample` plus callstack macros `_callstacks_for_callsites!` and `_callstacks_self_to_cumulative!`. Integration role: bridges Instruments sample callsites into the generic callstack summarization pipeline. Risks/study notes: assumes `instruments_sample.callsite_id` is present and meaningful; summary-tree performance relies on the explicit parent index.
