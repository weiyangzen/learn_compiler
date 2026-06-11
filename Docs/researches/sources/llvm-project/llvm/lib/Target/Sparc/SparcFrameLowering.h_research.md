# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcFrameLowering.h

Source group: `group-006586-a156cefe5a27`
Grouped report: `Docs/researches/groups/group-006586-a156cefe5a27_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcFrameLowering.h`
- Purpose: declaration of SPARC frame lowering behavior.
- Important symbols: `SparcFrameLowering`, overrides for prologue/epilogue/call-frame elimination/callee-save determination/frame-index references, plus private leaf-proc and SP-adjustment helpers.
- Dependencies/integration: subclasses `TargetFrameLowering`; used by the target machine/subtarget plumbing.
- Study notes: `targetHandlesStackFrameRounding()` returning true is a key contract with generic PEI logic and matches the custom ABI sizing in the `.cpp`.
