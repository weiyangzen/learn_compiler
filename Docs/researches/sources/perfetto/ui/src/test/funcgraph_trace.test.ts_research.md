# Research: sources/perfetto/ui/src/test/funcgraph_trace.test.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/test/funcgraph_trace.test.ts`
- Purpose: serial screenshot tests for CPU and thread funcgraph tracks on a large trace.
- Important flows: marked `test.slow()`, opens `ui-funcgraph.pftrace`, expands CPU/Funcgraph and a thread group, captures screenshots.
- Integration role: regression guard for funcgraph-specific track generation and rendering.
- Risk/study note: large trace and deep tree navigation make timing more fragile.
