# Research: sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVMCObjectFileInfo.h

Source group: `group-006561-6774a3f0944b`
Grouped report: `Docs/researches/groups/group-006561-6774a3f0944b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVMCObjectFileInfo.h`
Declares `RISCVMCObjectFileInfo`, overriding only text-section alignment logic and exposing a static helper taking `MCSubtargetInfo`. Integration is minimal and configuration-oriented. Study note: this class exists specifically so alignment can be feature-sensitive rather than purely triple-sensitive.
