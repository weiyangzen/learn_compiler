# Research: sources/llvm-project/llvm/lib/Target/Xtensa/XtensaInstrInfo.h

Source group: `group-006638-de478572a993`
Grouped report: `Docs/researches/groups/group-006638-de478572a993_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaInstrInfo.h`
- Declares the Xtensa `TargetInstrInfo` subclass plus target-specific helpers for stack adjustment, immediate materialization, and branch manipulation.
- Key API: `adjustStackPtr`, `loadImmediate`, `getLoadStoreOpcodes`, stack-slot recognizers, branch analysis/insert/remove/reverse, and indirect-branch insertion.
- Dependencies: owns `XtensaRegisterInfo`, references `XtensaSubtarget`, includes generated instruction descriptors.
- Integration role: shared utility surface for frame lowering, register info, and later CFG/relaxation passes.
- Study note: this header is the best quick map of which non-pattern backend services Xtensa implements manually.
