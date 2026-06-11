# Research: sources/llvm-project/llvm/test/MC/ARM/branch-disassemble.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/branch-disassemble.s`
- Purpose: disassembly regression ensuring branch immediates are printed correctly for ARM and Thumb from actual object code.
- Important symbols/config: dual `RUN` lines for `cortex-a9` ARM and `cortex-m3` Thumb; local label `.Lbranch`; checks `b.w`/`b` disassembly shows correct target address and `imm` field comments.
- Dependencies/integration: crosses assembler and objdump disassembler; validates PC bias differences between ARM and Thumb.
- Risks/study notes: immediate comments differ (`#4` ARM vs `#8` Thumb) for the same source layout, which makes this a good compact study case for ISA-specific PC semantics.
