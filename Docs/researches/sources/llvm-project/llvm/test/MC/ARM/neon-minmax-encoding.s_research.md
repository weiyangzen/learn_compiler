# Research: sources/llvm-project/llvm/test/MC/ARM/neon-minmax-encoding.s

Source group: `group-006908-315ad755b6f6`
Grouped report: `Docs/researches/groups/group-006908-315ad755b6f6_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neon-minmax-encoding.s`
Purpose: MC-layer encoding test for NEON `vmax`/`vmin` across signed, unsigned, and `f32` element types on both `d` and `q` registers, including 2-operand alias forms that imply destination reuse. Important symbols/config: one `RUN` line drives `llvm-mc -mcpu=cortex-a8 -triple arm-unknown-unknown -show-encoding | FileCheck`; the checks assert exact emitted bytes and canonical pretty-printing such as `vmax.s8 d2, d2, d3`. Dependencies/integration: depends on ARM/NEON assembler parsing, alias canonicalization, and backend encoding tables; it is a regression fence for instruction selection inside the assembler, not codegen. Risks/study notes: coverage is broad for operand width/signedness/register class, but only positive cases are present; useful patterns are the side-by-side alias normalization and the differing opcode families for signed/unsigned/float max/min.
