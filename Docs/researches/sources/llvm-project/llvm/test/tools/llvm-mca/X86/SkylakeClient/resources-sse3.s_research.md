# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-sse3.s

Source group: `group-007146-98ada44e7226`
Grouped report: `Docs/researches/groups/group-007146-98ada44e7226_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-sse3.s`
- Purpose: focused Skylake resource test for SSE3 instructions, especially horizontal arithmetic (`hadd*`, `hsub*`), duplication moves, `lddqu`, and the system instructions `monitor`/`mwait`.
- Important configuration: same `llvm-mca`/`FileCheck` pipeline as the other Skylake tests, using `-mtriple=x86_64-unknown-unknown -mcpu=skylake -instruction-tables`; checks cover instruction metrics and aggregate/resource-by-instruction pressure.
- Important symbols/patterns: `monitor` and `mwait` are treated as side-effecting (`U`), with `mwait` notably modeled as heavy (`10` uOps, `20` latency, `2.50` throughput). Horizontal ops are intentionally expensive versus simple add/sub forms, with large `SKLPort5` usage.
- Dependencies: depends on the X86 instruction printer and Skylake scheduler tables for SSE3 plus system-instruction modeling. `lddqu` is checked as a pure load-form datapoint with no extra side-effect marking.
- Integration role: complements the large SSE2 baseline with SSE3-specific semantics that exercise different shuffle/horizontal execution resources and privileged-ish wait/monitor behavior.
- Risks and study notes: horizontal ops are good canaries for shuffle-pipeline modeling because they consume more uOps and port 5 pressure than plain packed arithmetic. `monitor`/`mwait` are also likely churn points if LLVM changes how it approximates uncommon system instructions.
