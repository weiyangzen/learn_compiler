# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsRegisterInfo.cpp

Source group: `group-006538-e953a2b77c8c`
Grouped report: `Docs/researches/groups/group-006538-e953a2b77c8c_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsRegisterInfo.cpp`
Implements target register information: PIC call register choice, pointer register class, register-pressure limits, callee-saved masks per ABI/FP mode/interrupt mode, reserved-register computation, frame-index elimination entrypoint, frame-register selection, and dynamic stack realignment eligibility. Dependencies include `MipsSubtarget`, `MipsTargetMachine`, `MipsFunctionInfo`, and generated register tables; integration is broad across RA/frame lowering/ABI lowering, and the main risks are the many ABI-mode branches plus policy-sensitive reservations such as GP, FP/S7, MSA control regs, DSP regs, and special Mips16 handling.
