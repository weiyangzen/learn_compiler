# Research: sources/llvm-project/llvm/lib/Target/Mips/Mips16RegisterInfo.h

Source group: `group-006532-db02c5a3e180`
Grouped report: `Docs/researches/groups/group-006532-db02c5a3e180_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/Mips16RegisterInfo.h`
- Purpose: declaration of the MIPS16 register-info subclass.
- Important symbols: `Mips16RegisterInfo` derives from `MipsRegisterInfo`; it overrides scavenging policy hooks, `saveScavengerRegister`, `intRegClass`, and private `eliminateFI`.
- Dependencies/integration: this is the interface paired with `Mips16RegisterInfo.cpp`; consumers are generic LLVM frame/index elimination and register allocation code through the `TargetRegisterInfo` vtable.
- Risks/study notes: the header is thin, so the main thing to track is which hooks MIPS16 intentionally changes versus inherited MIPS behavior. `eliminateFI` being private emphasizes it is only invoked via backend infrastructure.
