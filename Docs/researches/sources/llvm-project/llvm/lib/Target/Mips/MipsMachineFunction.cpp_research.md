# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsMachineFunction.cpp

Source group: `group-006538-e953a2b77c8c`
Grouped report: `Docs/researches/groups/group-006538-e953a2b77c8c_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsMachineFunction.cpp`
Implements `MipsFunctionInfo` runtime state for `MachineFunction`, mainly global base register materialization, EH/ISR spill-slot creation, call-site pointer metadata, and a reusable spill slot for `f64` move expansion. The key integration point is `initGlobalBaseReg`, which emits ABI-specific `$gp` setup sequences using `BuildMI` and subtarget/ABI queries; study this together with frame lowering and ISel post-processing, because the code is dense with O32/N32/N64, PIC/non-PIC, and Mips16/microMIPS branches, and it also exposes a hidden `mips-fix-global-base-reg` flag that is not consumed in the visible code.
