# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SyntacoreSCR/SCR3_4_5-ALU.s

Source group: `group-007079-993401343a96`
Grouped report: `Docs/researches/groups/group-007079-993401343a96_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SyntacoreSCR/SCR3_4_5-ALU.s`
- Purpose: compares integer ALU/mul/div scheduling across Syntacore SCR3, SCR4, and SCR5 in both RV32 and RV64.
- Important symbols/config: six `RUN` lines vary `-mtriple` and `-mcpu`, then `FileCheck` uses shared and CPU-width-specific prefixes. The sequence stresses `div`, dependent `mul`, and dependent `add`.
- Dependencies/integration: integrates with per-CPU scheduler descriptions; resource names differ by core generation (`SCR3RV*_DIV`, `SCR4RV*_MUL`, etc.) but expected behavior is structurally aligned.
- Risks/study notes: RV64 divides are modeled slower than RV32 (`11` vs `8` cycles), while SCR3/4/5 share the same ALU-side expectations here. This is a focused latency/resource test, not a dispatch-width stress test, since all checked cores use width 1.
