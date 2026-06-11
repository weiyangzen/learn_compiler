# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXRegisterInfo.cpp

Source group: `group-006543-42f31df460f2`
Grouped report: `Docs/researches/groups/group-006543-42f31df460f2_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXRegisterInfo.cpp`
Purpose: implements register naming, reserved-register policy, frame-index elimination, and DWARF/debug register mapping for NVPTX.

Key symbols/configuration: `getNVPTXRegClassName`, `getNVPTXRegClassStr`, `getReservedRegs`, `eliminateFrameIndex`, `getFrameRegister`, `getFrameLocalRegister`, `encodeRegisterForDwarf`, `addToDebugRegisterMap`, `getDwarfRegNum`.

Dependencies/integration: tied to generated register info (`NVPTXGenRegisterInfo.inc`), `NVPTXInstPrinter` register names, `MachineFrameInfo`, and `NVPTXTargetMachine` bitness.

Risks: frame-index elimination assumes the next operand is an immediate displacement. DWARF encoding uses CUDA-GDB’s register-name packing scheme and silently returns 0 for names longer than 8 bytes.

Study notes: notable backend quirk is treating `%Depot` as `%SP` for debug encoding because CUDA-GDB handles it better.
