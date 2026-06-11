# Research: sources/llvm-project/llvm/lib/Target/PowerPC/GISel/PPCLegalizerInfo.h

Source group: `group-006544-180bf127c878`
Grouped report: `Docs/researches/groups/group-006544-180bf127c878_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/GISel/PPCLegalizerInfo.h`
- Purpose: declares the `PPCLegalizerInfo` class.
- Important symbols: the class itself and its constructor taking `const PPCSubtarget &`.
- Integration: tiny header that exposes the target legalizer to the rest of the PowerPC GlobalISel pipeline.
- Study notes: there is no extra API surface here; all policy lives in the constructor implementation.
