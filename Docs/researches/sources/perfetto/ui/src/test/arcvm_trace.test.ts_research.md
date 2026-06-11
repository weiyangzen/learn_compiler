# Research: sources/perfetto/ui/src/test/arcvm_trace.test.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/test/arcvm_trace.test.ts`
- Purpose: serial screenshot tests for machine-labeled sched and ftrace tracks on an ARCVM trace.
- Important flows: load `arcvm_trace.pb.gz`, capture default timeline, expand `Ftrace Events`, capture again.
- Integration role: verifies cross-machine labeling behavior in the UI.
- Risk/study note: coverage is visual only; assertions are implicit in screenshot diffs.
