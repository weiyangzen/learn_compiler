# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchRegisterInfo.cpp

Source group: `group-006524-1b54ba144e7d`
Grouped report: `Docs/researches/groups/group-006524-1b54ba144e7d_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchRegisterInfo.cpp`
Purpose: implements physical register policy, frame-index elimination, reserved registers, and stack realignment checks.
Important symbols/configuration: constructor sets `R1` as RA in generated base class; `getCalleeSavedRegs`/`getCallPreservedMask` dispatch on calling convention and ABI; `getReservedRegs` reserves `r0`, `tp`, `sp`, `r21`, optional `fp`/`bp`; `eliminateFrameIndex` rewrites FI operands and expands CFR pseudo spill/reload.
Dependencies: `LoongArchFrameLowering`, `LoongArchInstrInfo`, generated register info, `MachineInstrBuilder`, `TargetFrameLowering`, `StackOffset`.
Integration role: central register allocator/frame lowering hook; resolves stack references into legal base+offset forms and synthesizes scratch-register sequences when offsets are too large or misaligned for vector-element store encodings.
Risks: `eliminateFrameIndex` has many opcode-specific offset legality checks and special cases; adding new FI-consuming ops without updating this file is risky. The “temporary placeholder” comment suggests the implementation is intentionally minimal in some areas.
Study notes: the vector element store cases (`VSTELM_*`/`XVSTELM_*`) are a good example of target-specific immediate constraints leaking into frame-index elimination.
