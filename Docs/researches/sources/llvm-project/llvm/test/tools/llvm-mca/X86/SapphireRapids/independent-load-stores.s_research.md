# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/independent-load-stores.s

Source group: `group-007134-a44081bea728`
Grouped report: `Docs/researches/groups/group-007134-a44081bea728_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/independent-load-stores.s`
- Purpose: checks Sapphire Rapids memory-dependence behavior for a sequence of disjoint read-modify-write memory ops under alias-disabled and alias-enabled modes.
- Important configuration: two `RUN` lines differ only by `-noalias=false`; `FileCheck` uses `ALL`, `NOALIAS`, and `YESALIAS` prefixes to compare the same instruction stream under optimistic vs conservative alias assumptions.
- Important symbols/data: ten `addq $44, offset(%r14)` operations use distinct offsets. With default/no-alias behavior, total cycles are `1014`; with aliasing forced, cycles jump to `12003`, and the timeline shows long serialized waits. Instruction-table expectations remain identical in both modes (`4` uOps, `12` latency, `0.50` RThroughput each).
- Dependencies/integration: depends on `llvm-mca`’s memory-dependency analysis, Sapphire Rapids port model, timeline output, and prefix-sensitive `FileCheck` validation.
- Risks: this test is intentionally sensitive to alias-analysis defaults and store/load queue modeling. Any change to default `-noalias` handling or dependence heuristics will change both macro metrics and the timeline/wait sections.
- Study notes: this is a behavior test more than a pure scheduling test. It demonstrates that identical per-instruction scheduling data can still yield radically different block throughput when the memory-dependence model changes.
