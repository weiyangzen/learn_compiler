# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcRegisterInfo.h

Source group: `group-006588-d613f749fc85`
Grouped report: `Docs/researches/groups/group-006588-d613f749fc85_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcRegisterInfo.h`
Purpose: declares the SPARC `TargetRegisterInfo` implementation surface.

Important symbols/configuration: exposes overrides for callee-saved/preserved masks, reserved regs, pointer reg class, frame-index elimination, and frame register. Stores only one target-specific bit: `Is64Bit`.

Dependencies/integration: generated `SparcGenRegisterInfo.inc` provides most static metadata; this wrapper supplies dynamic policy driven by subtarget and ABI.

Risks: interface is small, so most subtlety is in the `.cpp`; callers expect these overrides to remain aligned with the generated register classes and instruction operand constraints.

Study notes: use this header mainly to locate the backend hooks SPARC customizes.
