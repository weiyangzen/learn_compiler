# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-sse4a.s

Source group: `group-007161-32c52a69de34`
Grouped report: `Docs/researches/groups/group-007161-32c52a69de34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-sse4a.s`
Purpose and integration: covers AMD-specific SSE4a instructions on Znver2, which is especially relevant because Znver2 is an AMD target. The file verifies support for `extrq`, `insertq`, and scalar non-temporal stores.

Important symbols/configuration: only six instructions are present: register and immediate forms of `extrq`/`insertq`, plus `movntsd` and `movntss`. The `CHECK` blocks assert simple latency/throughput/resource expectations.

Dependencies: standard `llvm-mca`/`FileCheck` flow with `-mcpu=znver2`; this file is narrower than the SSE/SSE4.x files and functions as a target-specific supplement.

Risks and study notes: because coverage is minimal, any scheduling-model change for these AMD-only instructions will surface immediately. `movntsd/movntss` are useful study cases: they are store-only forms with AGU pressure and no explicit side-effect flag, unlike some fence/cache-control instructions elsewhere.
