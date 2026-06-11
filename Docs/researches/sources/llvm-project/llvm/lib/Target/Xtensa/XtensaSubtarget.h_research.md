# Research: sources/llvm-project/llvm/lib/Target/Xtensa/XtensaSubtarget.h

Source group: `group-006639-bd99137d588a`
Grouped report: `Docs/researches/groups/group-006639-bd99137d588a_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaSubtarget.h`
- Declares the Xtensa subtarget object, stores generated boolean feature flags from `XtensaGenSubtargetInfo.inc`, and provides accessors for frame lowering, instruction info, register info, target lowering, and SelectionDAG info.
- Important symbols are the many `has*()` feature queries (`hasDensity`, `hasMAC16`, `hasWindowed`, `hasSingleFloat`, etc.) and `isWindowedABI()`; this header is the central integration contract consumed by Xtensa codegen components, so feature naming must stay aligned with TableGen-generated fields.
