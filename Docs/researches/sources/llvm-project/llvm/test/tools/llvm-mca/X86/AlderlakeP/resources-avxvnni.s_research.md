# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-avxvnni.s

Source group: `group-007083-1b8dd57a3672`
Grouped report: `Docs/researches/groups/group-007083-1b8dd57a3672_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-avxvnni.s`
- Purpose/integration: llvm-mca regression for Alder Lake P AVX-VNNI instruction-table data, driven by `llvm-mca -mcpu=alderlake -instruction-tables | FileCheck`; it covers `{vex}` `vpdpbusd`, `vpdpbusds`, `vpdpwssd`, and `vpdpwssds` in XMM/YMM register and memory-source forms, asserting 1 uOp / 5-cycle latency for register forms and 2 uOps / 13-cycle latency for memory forms, plus port usage concentrated on `ADLPPort00/01` with load pressure on `02/03/10`.
- Risks/study notes: the file is entirely scheduler-model validation, so failures usually mean Alder Lake itinerary/resource definitions changed rather than assembler semantics; notable pattern is identical modeled cost for XMM vs YMM here, and identical saturation vs non-saturation variants, which is worth checking if backend tables are later split by width or opcode.
