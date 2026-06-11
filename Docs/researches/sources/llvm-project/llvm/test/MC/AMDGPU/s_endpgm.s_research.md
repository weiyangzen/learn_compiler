# Research: sources/llvm-project/llvm/test/MC/AMDGPU/s_endpgm.s

Source group: `group-006899-af274a5bde2f`
Grouped report: `Docs/researches/groups/group-006899-af274a5bde2f_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/s_endpgm.s`
Purpose: tests canonical whitespace, encoding, and object/disassembly behavior for `s_endpgm` with omitted/default/explicit operands. Important symbols/configuration: `WHITESPACE`, `GCN`, and `BIN` checks distinguish pure asm printing from encoding and disassembly. Dependencies/integration: covers parser normalization of `s_endpgm`, especially `s_endpgm` vs `s_endpgm 0` vs `s_endpgm 1`. Risks/study notes: this is a nice example of default-operand canonicalization affecting both textual output and binary identity.
