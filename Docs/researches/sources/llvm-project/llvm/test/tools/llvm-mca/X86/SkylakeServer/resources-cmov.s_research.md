# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-cmov.s

Source group: `group-007153-b6be957b35f4`
Grouped report: `Docs/researches/groups/group-007153-b6be957b35f4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-cmov.s`
- Purpose: broad coverage for conditional moves across all condition codes and widths (`w/l/q`), both register and memory sources.
- Important symbols/config: exhaustive opcode list plus checks for two special cases: `cmovbe*` and `cmova*` are modeled as 2 uOps / 2-cycle latency, unlike most other `cmov*` forms.
- Dependencies/integration: depends on condition-code-specific instruction aliases, memory folding rules, and the SKX port model; resource tables show most reg forms split across ports 0 and 6, while memory forms add ports 2/3.
- Risks/study notes: this file is intentionally redundant to catch alias-specific scheduling regressions. The asymmetry for `be/a` forms is the main detail worth remembering.
