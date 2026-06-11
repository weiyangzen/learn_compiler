# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-bmi1.s

Source group: `group-007083-1b8dd57a3672`
Grouped report: `Docs/researches/groups/group-007083-1b8dd57a3672_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-bmi1.s`
- Purpose/integration: validates Alder Lake P modeling for BMI1 integer ops: `andn`, `bextr`, `blsi`, `blsmsk`, `blsr`, and `tzcnt` across 16/32/64-bit and load variants; `andn`/`bls*` are cheap 1-uOp register ops, `bextr` is modeled heavier at 2-3 uOps, and `tzcnt` is 1 uOp with 3-cycle latency plus load penalties.
- Risks/study notes: this test ties mnemonic aliases to canonical disassembly (`andnl`, `bextrl`, `tzcntw`, etc.), so churn can come from either asm printing or scheduler data; port pressure shows `bextr` is the main outlier using `ADLPPort00/01/06`, while most other ops are single-port-1 style with standard load-port additions.
