# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZFrameLowering.h

Source group: `group-006590-7c2ef78d575e`
Grouped report: `Docs/researches/groups/group-006590-7c2ef78d575e_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZFrameLowering.h`
- Purpose: declares the SystemZ frame-lowering interface and splits ABI-specific behavior into `SystemZELFFrameLowering` and `SystemZXPLINKFrameLowering`.
- Important symbols/configuration: base class `SystemZFrameLowering` stores pointer size, exposes `create`, `emitIncrement`, `getBackchainOffset`, `getReturnAddressOffset`, and `getOrCreateFramePointerSaveIndex`, and overrides `allocateScavengingFrameIndexesNearIncomingSP` to disable the generic x86-like scavenging-slot placement heuristic.
- ELF interface: adds `RegSpillOffsets`, object-ordering override, packed-stack helpers, ABI-specific return-address/backchain offsets, custom `getFrameIndexReference`, stack probing, and standard PEI hooks for callee-save handling and prologue/epilogue emission.
- XPLINK interface: declares its own spill-offset map, frame-layout finalization routine, ABI-specific prologue/epilogue and probing hooks, and fixed return-address/backchain rules distinct from ELF.
- Dependencies/integration: depends on `TargetFrameLowering`, `SystemZMachineFunctionInfo`, `SystemZInstrBuilder`, and `SystemZMCTargetDesc`; this header defines the contracts consumed by the implementation file and by generic LLVM frame-lowering/PEI infrastructure.
- Risks/study notes: most “policy” is in the `.cpp`; this header is still useful for understanding which behavior is ABI-polymorphic versus shared. The inline offset accessors show the first key ELF/XPLINK layout differences before reading the implementation.
