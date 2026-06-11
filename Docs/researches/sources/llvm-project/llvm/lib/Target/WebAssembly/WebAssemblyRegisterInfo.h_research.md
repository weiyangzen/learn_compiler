# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyRegisterInfo.h

Source group: `group-006607-b98488ad152d`
Grouped report: `Docs/researches/groups/group-006607-b98488ad152d_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyRegisterInfo.h`
- Purpose: declares `WebAssemblyRegisterInfo`, the target-specific `TargetRegisterInfo` subclass.
- Important symbols/config: overrides for callee-saved regs, reserved regs, frame-index elimination, frame-register query, pointer reg class, no-preserved mask, and constrained reg-class lookup.
- Dependencies/integration: includes generated register-info header and is consumed broadly by machine passes and instruction info.
- Risks/study notes: interface is thin; most interesting target behavior lives in the `.cpp`. Returning `nullptr` from `getNoPreservedMask` documents that this target does not use that mechanism.
