# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZicfiss.td

Source group: `group-006571-637a70b70959`
Grouped report: `Docs/researches/groups/group-006571-637a70b70959_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZicfiss.td`
- Purpose: implements shadow-stack / control-flow-integrity instructions from `Zicfiss`, including mappings into `Zimop` and `Zcmop` encoding spaces.
- Important symbols/configuration: `RVC_SSInst` compressed template; standard-space ops `SSPOPCHK`, `SSRDP`, `SSPUSH` available under `HasStdExtZimop`; compressed ops `C_SSPUSH`, `C_SSPOPCHK` under `HasStdExtZcmop`; atomic shadow-stack swap `SSAMOSWAP_[W/D]`; pseudos expanding to `MOP_*`; compression and alias rules for `c.mop.1` and `c.mop.5`.
- Dependencies: tied to special register `SSP`, may-be-op files (`Zimop`, `Zcmop`), and AMO infrastructure.
- Integration role: stitches security-oriented instructions across multiple encoding spaces and ensures assembler/disassembler prefer security names over generic mop names.
- Risks: behavior is spread across real instructions, pseudos, compression, and aliases. Emit priority is important for printed syntax correctness.
- Study notes: this file only partly depends on `HasStdExtZicfiss`; some opcodes are intentionally exposed whenever `Zimop/Zcmop` exists per psABI policy.
