# Research: sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVRegisterBanks.td

Source group: `group-006560-2d8baafa936b`
Grouped report: `Docs/researches/groups/group-006560-2d8baafa936b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVRegisterBanks.td`
- Purpose: TableGen source defining the three register banks exported to GlobalISel.
- Important symbols/configuration: `GPRBRegBank` over `GPR`, `FPRBRegBank` over `FPR64`, `VRBRegBank` over `VRM8`.
- Dependencies: feeds `RISCVGenRegisterBank.inc`, which the C++ bank-info code uses.
- Integration role: the root declarative source for bank generation. The C++ heuristics in `RISCVRegisterBankInfo.cpp` assume exactly these banks exist.
- Risks: `FPRB` is declared over `FPR64`, while the C++ side still maps 16/32/64-bit FP values into that bank; this is normal for subregister-capable banks but worth remembering when tracing constraints.
- Study notes: minimal file, but it explains why the bank-info implementation talks about only three banks and why vector values all collapse into one `VRB` bank with size-based mappings.
