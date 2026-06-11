# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchRegisterInfo.h

Source group: `group-006524-1b54ba144e7d`
Grouped report: `Docs/researches/groups/group-006524-1b54ba144e7d_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchRegisterInfo.h`
Purpose: public declaration of `LoongArchRegisterInfo`, exposing target register hooks to the rest of codegen.
Important symbols/configuration: overrides for callee-saved masks, reserved regs, pointer register class, frame-index elimination, frame register, scavenging requirements, and stack realignment.
Dependencies: generated `LoongArchGenRegisterInfo.inc` and LLVM `TargetRegisterInfo`.
Integration role: thin interface layer used by instruction info, frame lowering, and register allocation.
Risks: mostly declarative; behavioral risk lives in the `.cpp`, but the always-true scavenging hooks are an important contract for later passes.
Study notes: this header is short because nearly all target policy is either generated or implemented in the `.cpp`.
