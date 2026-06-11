# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_asm_exp.s

Source group: `group-006887-718ff2702680`
Grouped report: `Docs/researches/groups/group-006887-718ff2702680_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_asm_exp.s`
- Purpose: encoding test for `exp` export instructions on `gfx900`.
- Important symbols/configuration: covers targets `mrt0`, `mrtz`, `null`, `param0`, `pos0`; tests component presence via `off` vs `vN`, flags `compr`, `done`, `vm`, and normalization of negated forms like `nocompr`, `nodone`, `novm`.
- Dependencies/integration: exercises the EXP parser/printer, target selector encoding, enable-mask generation from `off` operands, and flag-bit emission.
- Risks/study notes: this file doubles as a readable map from EXP syntax to enable-mask bits; if export flag defaults or pretty-print normalization change, failures will often be formatting-related rather than opcode-related.
