# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-bmi1.s

Source group: `group-007160-442d9c49c642`
Grouped report: `Docs/researches/groups/group-007160-442d9c49c642_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-bmi1.s`
- Purpose: checks Znver2 instruction-table modeling for BMI1 scalar bit-manipulation instructions: `andn`, `bextr`, `blsi`, `blsmsk`, `blsr`, and `tzcnt`.
- Important symbols/config: register and memory-source variants are paired for 32-bit and 64-bit forms, plus `tzcntw`; expected mnemonics in output are canonicalized (`andnl`, `bextrl`, `tzcntq`, etc.).
- Dependencies/integration: tied to `llvm-mca` plus `FileCheck`; validates that memory operands add load/uOp cost while core ALU execution stays on `Zn2ALU0-3`.
- Notable visible behavior: `andn`/`bextr` are cheap (`1` uOp, latency `1`, throughput `0.25`) while `blsi`/`blsmsk`/`blsr`/`tzcnt` are modeled as `2` uOps and slower throughput `0.50`; memory forms add one uOp and AGU pressure.
- Risks/study notes: small file, good for spotting scalar-bitop regressions quickly; it only checks modeled performance numbers, not flag semantics or BMI1 decode/feature gating.
