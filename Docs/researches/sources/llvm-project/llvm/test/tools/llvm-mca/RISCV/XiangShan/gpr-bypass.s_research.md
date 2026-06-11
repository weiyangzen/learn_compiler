# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/XiangShan/gpr-bypass.s

Source group: `group-007079-993401343a96`
Grouped report: `Docs/researches/groups/group-007079-993401343a96_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/XiangShan/gpr-bypass.s`
- Purpose: broad XiangShan Nanhu integer/GPR bypass and dependency-chain regression covering base ISA, branches, `M`, `Zba`, `Zbb`, and load-use cases.
- Important symbols/config: a long single-register dependency chain mixes 1-cycle ALU ops, 3-cycle multiply/popcount/bitcount-class ops, branches, loads, and a final `jr`. `-timeline` output is heavily checked.
- Dependencies/integration: relies on many Nanhu resources (`XS2ALU`, `XS2MDU`, `XS2LD`, `XS2MISC`) and on assembler aliases such as `sltiu ... 1` printing as `seqz`.
- Risks/study notes: this is the densest test in the set and is good at catching rename/bypass/timeline regressions. Queue wait grows across the chain, especially around multiply, population-count, and load-to-use transitions, so small scheduler changes can cascade into many check updates.
