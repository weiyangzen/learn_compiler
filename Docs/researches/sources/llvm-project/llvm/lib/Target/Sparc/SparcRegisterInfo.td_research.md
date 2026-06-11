# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcRegisterInfo.td

Source group: `group-006588-d613f749fc85`
Grouped report: `Docs/researches/groups/group-006588-d613f749fc85_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcRegisterInfo.td`
Purpose: canonical TableGen description of SPARC registers, subregisters, aliases, register classes, alt names, and DWARF numbers.

Important symbols/configuration: defines integer regs `G/O/L/I`, FP regs `F/D/Q`, coprocessor regs, state/ancillary/privileged regs, pair aliases like `G0_G1`, and subreg indices `sub_even`, `sub_odd`, `sub_even64`, `sub_odd64`. `ICC`, `FCC0-3`, `FSR`, `Y`, `ASR*`, `PSR/WIM/TBR`, and `PRRegs` expose control-state space. Register classes include `IntRegs`, `IntPair`, `I64Regs`, `FPRegs`, `DFPRegs`, `QFPRegs`, `FCCRegs`, argument register classes, and non-allocatable `ASRRegs`/`Coproc*`.

Dependencies/integration: feeds generated register info used by asm parsing, disassembly, allocation, calling convention lowering, and instruction operand typing. Comments note V8/V9 aliasing issues and that `I64Regs` is a stricter subclass of `IntRegs`.

Risks: register naming overlaps are delicate: `O6` is named `"sp"` and `I6` `"fp"`, ASR alt names can be accepted too broadly, and unaliased double registers exist only for V9-like environments. Class ordering affects allocation preferences and pair alignment assumptions.

Study notes: this is the register model root. The comments around double/quad FP aliasing and `ASR` alternate names explain several later backend quirks.
