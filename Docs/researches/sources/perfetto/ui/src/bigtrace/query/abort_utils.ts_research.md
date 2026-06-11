# Research: sources/perfetto/ui/src/bigtrace/query/abort_utils.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/query/abort_utils.ts`
Tiny helper to propagate parent aborts into child controllers. `forwardAbort()` immediately aborts if the parent is already aborted, otherwise installs a one-shot listener and returns a detacher for `finally` cleanup. Integration role is cancellation hygiene inside `QueryRunner`; risk is low, but callers must remember to invoke the detacher.
