# Research: sources/llvm-project/llvm/test/Instrumentation/Instrumentor/counters_config.json

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/counters_config.json`
Purpose: small counter-style instrumentation config. Important config enables pre-load IDs, disables pre-store IDs, and enables post load/store IDs under runtime prefix `__instrumentor_`. Dependencies/integration: likely used to verify lightweight call emission rather than full value plumbing. Risks/study notes: a good minimal baseline for understanding how per-instruction hooks are toggled.
