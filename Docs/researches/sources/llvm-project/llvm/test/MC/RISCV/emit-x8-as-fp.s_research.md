# Research: sources/llvm-project/llvm/test/MC/RISCV/emit-x8-as-fp.s

Source group: `group-006935-560d68272178`
Grouped report: `Docs/researches/groups/group-006935-560d68272178_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/emit-x8-as-fp.s`
- Purpose: verifies disassembly/printing option `-M emit-x8-as-fp`.
- Important symbols/config: same encodings are checked under default naming (`s0`), FP-emission naming (`fp`), and numeric mode (`x8`). Instructions are `sw`/`lw` using base register 8.
- Dependencies/integration: purely affects printer naming, not encoding or parsing.
- Risks/study notes: useful for separating parse aliases (`s0`, `fp`, `x8`) from output policy. The test confirms all three spellings assemble identically.
