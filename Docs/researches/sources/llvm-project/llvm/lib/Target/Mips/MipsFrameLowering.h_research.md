# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsFrameLowering.h

Source group: `group-006534-5db26569cb3c`
Grouped report: `Docs/researches/groups/group-006534-5db26569cb3c_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsFrameLowering.h`
- Purpose: declares the common `MipsFrameLowering` base used by concrete MIPS16 and standard MIPS frame-lowering implementations.
- Important symbols/config: stores `const MipsSubtarget &STI`, overrides `hasFPImpl`, `allocateScavengingFrameIndexesNearIncomingSP` (hardcoded `false`), `enableShrinkWrapping` (`true`), and `eliminateCallFramePseudoInstr`; exposes `hasBP()` and protected `estimateStackSize()`.
- Dependencies/integration/risks: inherits from `TargetFrameLowering` with `StackGrowsDown` and fixed local area offset `0`; factory functions for `Mips16` and `MipsSE` are declared here. Risk/study note: this header is thin, but its default shrink-wrapping enablement and scavenging choice influence later prologue/epilogue behavior even though the detailed logic lives elsewhere.
