# Research: sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZMCTargetDesc.cpp

Source group: `group-006589-62c8556cdaf6`
Grouped report: `Docs/researches/groups/group-006589-62c8556cdaf6_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZMCTargetDesc.cpp`
Purpose: central MC registration and dialect/object-mode switching for the SystemZ target. Important symbols/configuration: exposes register-number maps (`GR*`, `FP*`, `VR*`, `AR*`, `CR*`), lazy `getFirstReg`, `GNUAsOnzOSCL` temporary flag, and factories for `MCAsmInfo`, `MCInstrInfo`, `MCRegisterInfo`, `MCSubtargetInfo`, printers, streamers, and target streamers. Dependencies/integration: ties together GNU vs HLASM inst printers/streamers, ELF vs GOFF target streamers, and all `TargetRegistry::Register*` hooks used by LLVM initialization. Risks/study notes: z/OS behavior can be forcibly routed through GNU syntax via a command-line switch, so callers must not assume triple alone determines assembly syntax.
