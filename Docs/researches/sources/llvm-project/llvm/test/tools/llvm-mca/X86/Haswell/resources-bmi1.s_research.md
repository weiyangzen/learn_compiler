# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-bmi1.s

Source group: `group-007113-2412f07475f2`
Grouped report: `Docs/researches/groups/group-007113-2412f07475f2_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-bmi1.s`

- Purpose: targeted Haswell instruction-table regression set for BMI1 instructions: `andn`, `bextr`, `blsi`, `blsmsk`, `blsr`, and `tzcnt`.
- Important structure/config: register and memory variants are paired for each opcode so the checks capture both base execution cost and the extra load-side pressure from memory operands.
- Visible model facts: `andn`/`blsi`/`blsmsk`/`blsr` are simple 1-uOp register ops with 0.5 throughput; `bextr` is heavier at 2 uOps register / 3 uOps memory; `tzcnt{w,l,q}` is slower, with latency 3 and throughput 1.0.
- Dependencies/integration: depends on X86 BMI1 decoding plus Haswell resource tables; output uses canonical suffixed mnemonics like `andnl`, `bextrl`, and `tzcntq`.
- Risks/study notes: coverage is narrow but precise; it catches schedule-table drift well, though it does not exercise flag semantics or corner cases beyond register-vs-memory operand cost differences.
