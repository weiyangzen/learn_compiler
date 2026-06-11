# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchInstrInfo.h

Source group: `group-006522-b03a5e8ec4c5`
Grouped report: `Docs/researches/groups/group-006522-b03a5e8ec4c5_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchInstrInfo.h`
- Purpose: declares the public MIR-level interface implemented in `LoongArchInstrInfo.cpp`.
- Important symbols:
  - `LoongArchInstrInfo` derives from `LoongArchGenInstrInfo`; owns `RegInfo` and a protected `STI` reference.
  - Exposes the same main services implemented in the `.cpp`: `copyPhysReg`, stack-slot load/store helpers, branch analysis/mutation, indirect branch insertion, target-flag serialization, address-mode folding, and `movImm`.
  - Namespace helper `LoongArch::isSEXT_W` identifies `addi.w rd, rs, 0`.
  - Floating-point classification mask constants (`FClassMask*`) are defined here for reuse by selection patterns.
- Dependencies/configuration:
  - Includes `LoongArchRegisterInfo.h` and generated `LoongArchGenInstrInfo.inc`.
  - Depends on `LoongArchSubtarget` but only forward-declares it.
- Integration role: header boundary between TableGen-generated instruction metadata and hand-written target instruction behavior. The mask constants are also consumed by TableGen DAG transforms in `LoongArchInstrInfo.td`.
- Risks:
  - The comment on `movImm` is simpler than the implementation reality; callers still need to respect LA32/LA64 constraints.
  - `STI` is protected, so subclasses/helpers may easily accumulate subtarget-dependent behavior here.
- Study notes:
  - Use this file as the compact index of MIR hooks; the `.cpp` fills in policy.
  - The `FClassMask*` constants are important because they tie IR-level FP class checks to backend-specific encodings.
