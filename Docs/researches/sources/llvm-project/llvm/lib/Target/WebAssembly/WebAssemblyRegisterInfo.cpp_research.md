# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyRegisterInfo.cpp

Source group: `group-006607-b98488ad152d`
Grouped report: `Docs/researches/groups/group-006607-b98488ad152d_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyRegisterInfo.cpp`
- Purpose: target register-info implementation covering reserved regs, frame-index elimination, frame-register selection, pointer reg class, and reg-bank-to-reg-class constraints.
- Important symbols/config: reserves `SP32/SP64/FP32/FP64`; `eliminateFrameIndex`; `getFrameRegister`; `getPointerRegClass`; `getConstrainedRegClassForOperand`.
- Dependencies/integration: uses `WebAssemblyFrameLowering`, `WebAssemblyMachineFunctionInfo`, `MachineFrameInfo`, `MachineInstrBuilder`, and register-bank info from GISel.
- Behavior notes: folds frame offsets directly into load/store offsets or adjacent constants when possible; otherwise synthesizes explicit const+add instructions. `getFrameRegister` prefers virtualized frame base if `ReplacePhysRegs` already ran.
- Risks/study notes: several optimizations assume non-negative offsets and constant forms. Bank-to-class mapping must stay aligned with `.td` bank definitions and generated register classes.
